# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192d/hw_common.h

## Purpose
This header declares shared RTL8192D hardware helper entry points used by bus-specific drivers.

## Important APIs/Data Structures
It exposes functions for beacon stopping/resuming, generic hardware register get/set, LLT writes, hardware security configuration, QoS initialization, EEPROM info loading, rate-table updates, channel access settings, GPIO radio checks, and CAM key setup.

## Control Flow
There is no executable control flow. The prototypes define the common hardware-service surface that PCI-specific code calls directly or through `rtlpriv->cfg->ops`.

## Dependencies
The declarations require rtlwifi and mac80211 types including `struct ieee80211_hw`, `struct ieee80211_sta`, and key/encryption argument types. Implementations live in `hw_common.c`.

## Integration Points
`rtl8192de/hw.c` wraps or delegates to these helpers for most hardware variables. Other common modules call `rtl92d_set_hw_reg`, `rtl92d_update_hal_rate_tbl`, and key/security helpers through the operations table.

## Risks
Prototype drift against bus-specific operation tables would break builds. Since the API takes loosely typed `u8 *val` arguments for many hardware variables, callers must pass exactly the expected object type.

## Test/Build Signals
Successful RTL8192DE compilation validates function signatures. Runtime validation is indirect through hardware init, association, security, rate adaptation, and RF-kill behavior.
