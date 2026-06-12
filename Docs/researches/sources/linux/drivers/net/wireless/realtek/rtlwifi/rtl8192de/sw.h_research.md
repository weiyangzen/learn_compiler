# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192de/sw.h

## Purpose
`sw.h` exposes the RTL8192DE global spinlocks defined in `sw.c`. These locks coordinate shared dual-MAC power, firmware-download, and power/EFUSE critical sections.

## Important APIs and Data Structures
The file declares `globalmutex_power`, `globalmutex_for_fwdownload`, and `globalmutex_for_power_and_efuse` as external `spinlock_t` objects. It declares no functions.

## Control Flow
There is no executable flow in the header. Consumers use these locks around register sequences that must not race between MAC0 and MAC1, especially power-on/off state transitions.

## Dependencies
The header assumes `spinlock_t` is visible to includers through Linux kernel headers. The definitions are provided by `sw.c`.

## Integration Points
`phy.c` includes this header for `globalmutex_power` in `rtl92d_phy_set_poweron()` and `rtl92d_phy_check_poweroff()`. Other local or shared RTL8192D files may use the firmware and EFUSE locks to serialize low-level operations.

## Risks
These globals serialize hardware side effects. Missing declarations would break builds; duplicated definitions would create separate locks and allow races. Lock ordering matters for callers, although this header does not encode an ordering policy.

## Test and Build Signals
Compile-time linkage should resolve all three lock symbols to `sw.c`. Runtime signals are absence of dual-MAC power-off timeout warnings and stable concurrent MAC operations.
