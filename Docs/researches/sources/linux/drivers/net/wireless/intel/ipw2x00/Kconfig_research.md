# Research: sources/linux/drivers/net/wireless/intel/ipw2x00/Kconfig

## Purpose
This Kconfig file defines configuration options for the legacy Intel PRO/Wireless 2100, 2200BG, and 2915ABG drivers plus the deprecated `LIBIPW` support stack they use.

## Important APIs/Data Structures
Main tristate symbols are `IPW2100`, `IPW2200`, and `LIBIPW`. Optional booleans include monitor/promiscuous/debug support for IPW2100 and IPW2200, radiotap and QoS support for IPW2200, and `LIBIPW_DEBUG`.

`IPW2100` and `IPW2200` depend on `PCI && CFG80211`, select Wireless Extensions private support, select firmware loading, and select `LIBIPW`. `LIBIPW` depends on `PCI && CFG80211` and selects crypto, ARC4, and CRC32 support.

## Control Flow
Kconfig presents driver prompts and conditionally presents feature prompts based on the selected driver. Selecting an IPW driver automatically selects the shared library stack and firmware loader. Monitor-mode options unlock radiotap/promiscuous options for IPW2200.

## Dependencies
The file depends on PCI, cfg80211, Wireless Extensions, firmware loader, crypto, and CRC32 Kconfig symbols. Help text references driver documentation and firmware installation requirements.

## Integration Points
The Intel top-level Kconfig sources this file under `WLAN_VENDOR_INTEL`. The ipw2x00 Makefile consumes `CONFIG_IPW2100`, `CONFIG_IPW2200`, and `CONFIG_LIBIPW` to build driver and library objects.

## Risks
These drivers require firmware at device initialization, and help text warns that built-in drivers may fail if firmware is not available before the root filesystem. The stack is deprecated in favor of mac80211, so future changes risk bitrot. Debug and monitor options increase module size or alter packet handling behavior.

## Test/Build Signals
Run Kconfig with `IPW2100=m/y`, `IPW2200=m/y`, monitor/radiotap/promiscuous/QoS/debug combinations, and `LIBIPW_DEBUG`. Build should show firmware loader, Wireless Extensions, crypto ARC4, and CRC32 dependencies selected as expected.
