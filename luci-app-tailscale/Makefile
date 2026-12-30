include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-tailscale
PKG_VERSION:=2.0.5
PKG_RELEASE:=1
PKG_PO_VERSION:=$(PKG_VERSION)
PKG_LICENSE:=Apache-2.0
PKG_MAINTAINER:=whzhni1

LUCI_TITLE:=LuCI app for Tailscale
LUCI_DESCRIPTION:=Tailscale management UI with an ucode rpcd backend and a self contained kernel updater
LUCI_DEPENDS:=+luci-base +rpcd-mod-ucode +ucode-mod-fs +ucode-mod-uci +ucode-mod-ubus +ucode-mod-html +curl

define Package/luci-app-tailscale/conffiles
/etc/config/tailscale
endef

include $(TOPDIR)/feeds/luci/luci.mk

define Build/Prepare/$(LUCI_NAME)
	$(SED) "s/^const ASSET_VERSION = '[^']*';/const ASSET_VERSION = '$(PKG_VERSION)-r$(PKG_RELEASE)';/" $(PKG_BUILD_DIR)/htdocs/luci-static/resources/tailscale/common.js
endef

define Package/$(PKG_NAME)/postinst
#!/bin/sh
[ -n "$${IPKG_INSTROOT}" ] && exit 0
if [ "$${PKG_UPGRADE}" != "1" ]; then
	/etc/init.d/tailscale enable
	( setsid /etc/init.d/tailscale start </dev/null >/dev/null 2>&1 & )
fi
/etc/init.d/rpcd reload >/dev/null 2>&1 || true
rm -rf /tmp/luci-*

exit 0
endef

define Package/$(PKG_NAME)/postrm
#!/bin/sh
[ -n "$${IPKG_INSTROOT}" ] && exit 0
LIB=/usr/libexec/tailscale
[ -e "$${LIB}/update.sh" ] && exit 0
CRON=/etc/crontabs/root
if grep -qE "^# tailscale-auto|$${LIB}/" "$${CRON}" 2>/dev/null; then
	TMP="$$(mktemp)" && grep -vE "^# tailscale-auto|$${LIB}/" "$${CRON}" >"$${TMP}"
	[ -n "$${TMP}" ] && cat "$${TMP}" >"$${CRON}" && rm -f "$${TMP}"
	/etc/init.d/cron restart >/dev/null 2>&1 || true
fi
[ "$$(readlink /usr/bin/tailscale 2>/dev/null)" = "$${LIB}/cli-dispatch.sh" ] && rm -f /usr/bin/tailscale
/etc/init.d/rpcd reload >/dev/null 2>&1 || true
rm -rf /tmp/luci-*

exit 0
endef

$(eval $(call BuildPackage,$(PKG_NAME)))
