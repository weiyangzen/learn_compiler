# Research: sources/linux/drivers/net/wireless/ath/ath9k/hw.h

## Purpose

This header defines the shared ath9k hardware abstraction. It provides device IDs, register access macros, timing and channel constants, capability flags, interrupt bits, calibration/channel/power/beacon/generic-timer structures, operation callback tables, the central `struct ath_hw`, bus operations, inline accessors, and public function prototypes for hardware initialization, reset, power, GPIO, RX/TX timing, TSF, beacon, PHY, family attach, Bluetooth coexistence, and WoW support.

## Important APIs/Data Structures

- Register macros `REG_READ`, `REG_WRITE`, `REG_READ_MULTI`, `REG_RMW`, buffered write/RMW helpers, `REG_RMW_FIELD`, `REG_READ_FIELD`, `REG_SET_BIT`, and `REG_CLR_BIT` abstract bus-specific register access through `struct ath_ops`.
- `enum ath9k_hw_caps`, `struct ath9k_hw_capabilities`, and `enum ath9k_int` define hardware feature and interrupt contracts.
- `struct ath9k_channel`, channel flag macros, `struct ath9k_hw_cal_data`, and calibration flags describe channel state and reusable calibration data.
- `struct ath_hw_private_ops` and `struct ath_hw_ops` are the callback tables populated by hardware-family attach code and invoked through `hw-ops.h`.
- `struct ath_hw` is the central hardware state object, containing register ops, device/mac80211/common state, revision/capability/configuration data, EEPROM union and ops, power/opmode/current channel, TX queues, interrupts, calibration state, ANI, INI arrays, generic timers, TX status ring state, PAPRD/BT/WoW/dynack/MSI fields, and platform hooks.
- `struct ath_bus_ops` describes bus type, cacheline/EEPROM hooks, and optional coexistence/ASPM hooks.

## Control Flow

- Driver probe fills low-level bus/register fields in `struct ath_hw`, then calls `ath9k_hw_init()` declared here.
- Initialization attaches callback tables, fills capabilities, and makes the helper prototypes in this header valid for runtime operations.
- Runtime code uses the declared APIs for reset, power changes, RX filter updates, TSF/beacon operations, GPIO/rfkill handling, TX power, timers, and diagnostics.
- Hardware-family attach declarations allow `hw.c` to select AR9002 or AR9003 implementations while sharing the same `struct ath_hw` contract.

## Dependencies

- Includes Linux Ethernet, delay, MMIO, and firmware headers.
- Includes ath9k internal headers `mac.h`, `ani.h`, `eeprom.h`, `calib.h`, `reg.h`, `reg_mci.h`, `phy.h`, `btcoex.h`, `dynack.h`, and the parent regulatory header.
- Depends on mac80211/cfg80211 types such as `struct ieee80211_hw`, `struct ieee80211_channel`, and `enum nl80211_iftype`.
- Optional declarations depend on `CONFIG_ATH9K_BTCOEX_SUPPORT` and `CONFIG_ATH9K_WOW`.

## Integration Points

- `htc_drv_init.c` allocates and fills `struct ath_hw`, including USB/WMI register ops and `struct ath_bus_ops`, before calling into the hardware core.
- `hw.c` implements most prototypes and mutates most fields declared here.
- `hw-ops.h` wraps the two operation tables declared here for common and hardware-family code.
- Other ath9k files consume capability fields, channel macros, power modes, interrupt bits, queue constants, and exported hardware APIs as their common contract.

## Risks

- `struct ath_hw` is broad shared state; changing field layout or semantics can affect initialization, reset, calibration, TX/RX, Bluetooth, timers, debug, and platform paths.
- Register macros assume `ah->reg_ops` is fully initialized. Calling them before bus setup will dereference invalid function pointers.
- Some constants are hardware ABI values, not arbitrary software choices; changing endpoint-independent values such as key table size, queue counts, timeout limits, or channel flags can break hardware programming.
- Conditional inline stubs for BT/WoW return benign defaults; callers must understand that features may silently be unavailable in a build.
- Channel, calibration, and EEPROM structures are shared across revisions; adding fields does not automatically make hardware-family code initialize or preserve them.

## Test/Build Signals

- Build signal: all consumers should compile against these declarations for both HTC USB and other ath9k buses, with configuration-dependent sections enabled and disabled.
- Static signal: `struct ath_hw_ops` and `struct ath_hw_private_ops` fields must match the wrappers in `hw-ops.h` and the attach code that populates them.
- Runtime signal: register macros should route through the correct bus implementation, whether WMI/USB or direct bus access.
- Capability signal: values filled in `struct ath9k_hw_capabilities` should be reflected correctly in mac80211 registration and runtime queue/RX/TX paths.
- Reset/power signal: public prototypes declared here should be usable after `ath9k_hw_init()` and should not be called after `ath9k_hw_deinit()` has made the hardware sleep unless the caller first wakes it.
