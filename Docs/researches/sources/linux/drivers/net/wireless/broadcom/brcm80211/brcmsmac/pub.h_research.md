# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/pub.h

## Purpose
This header defines the public brcmsmac common-driver interface and shared driver state visible across brcmsmac modules. It centralizes PHY/rate constants, antenna defaults, common BSS and rateset structures, public driver state, feature flags, and the main `brcms_c_*` API surface.

## Important APIs/Data Structures
Core data structures are `struct brcm_rateset`, `struct brcms_c_rateset`, `struct brcms_bss_info`, `struct brcms_pub`, and `struct brcms_antselcfg`. `struct brcms_pub` carries the public handle back to `brcms_c_info`, mac80211 hardware pointer, SI handle, runtime flags, board/SROM data, address, radio-disable state, counters, and debugfs directory.

The declared API covers attach/detach, up/down, reset/init, interrupt control, ISR/DPC handling, packet transmit, aggregation, protection updates, WME parameters, module registration, MAC suspend/enable, association and scan state, channel/rate/beacon settings, TSF access, TX power, radio state, mute/flush, and station/AP/adhoc start.

## Control Flow
This header does not implement behavior, but it defines lifecycle order for callers: attach a `brcms_c_info`, bring it up, run interrupt and packet paths, configure MAC/PHY state, then down and detach. Many declarations are used as cross-module entry points for mac80211 glue and internal subsystems.

## Dependencies
It includes Linux BCMA definitions, shared Broadcom Wi-Fi constants from `brcmu_wifi.h`, `types.h`, and `defs.h`. It references mac80211, sk_buff, BCMA, debugfs, counters, stations, and TX queue parameter types.

## Integration Points
This is the central contract between brcmsmac OS glue, core MAC code, PHY/STF/rate modules, AMPDU handling, and mac80211 operations. Shared structures such as `brcms_c_rateset` and `brcms_pub` are consumed by the rate, STF, PHY, and main control code.

## Risks
Many constants are cross-file ABI within the driver, especially rate masks, PHY type values, antenna defaults, and chain masks. `struct brcms_pub` is public mutable state, so lifetime and synchronization must be managed by callers. Any mismatch between declared APIs and implementation signatures breaks broad portions of the driver.

## Test/Build Signals
Build brcmsmac as a whole to verify all declarations resolve. Runtime signals include successful attach/up/down cycles, interrupt enable/disable, scan and association transitions, rate/channel configuration, TX/RX packet flow through mac80211, beacon/probe response updates, and TX power/radio state controls.
