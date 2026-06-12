# Research: sources/linux/drivers/net/ethernet/oki-semi/pch_gbe/Kconfig

## Purpose
This Kconfig file defines `PCH_GBE`, the driver option for Intel EG20T PCH and compatible OKI/Rohm ML7223/ML7831 Gigabit Ethernet controllers.

## Important APIs/Data Structures
`PCH_GBE` is a tristate symbol named "OKI SEMICONDUCTOR IOH(ML7223/ML7831) GbE". It depends on `PCI`, `PTP_1588_CLOCK`, and one of `MIPS_GENERIC`, `X86_32`, or `COMPILE_TEST`. It selects `MII`, `PTP_1588_CLOCK_PCH`, and `NET_PTP_CLASSIFY`.

## Control Flow
When the symbol is enabled as built-in or module, kbuild compiles the PCH GbE object list from the local Makefile. The selected helper symbols ensure MII ioctl support, PCH PTP clock support, and PTP packet classification are available to the implementation.

## Dependencies
The driver is limited to PCI-capable systems with the required PTP infrastructure. Architecture dependencies reflect the supported embedded platforms plus compile-test coverage. Runtime hardware support includes Intel EG20T PCH and compatible OKI/Rohm IOH devices.

## Integration Points
This symbol is sourced through the OKI vendor Kconfig and consumed by both the vendor Makefile and the `pch_gbe/Makefile`. It also constrains the code paths in `pch_gbe_main.c` that use PCI, PTP timestamping, MII, and net PTP classification facilities.

## Risks
The hard dependency on `PTP_1588_CLOCK` means the Ethernet driver cannot be selected unless PTP support is available, even if a user only wants basic networking. The architecture dependency narrows normal visibility, so compile-test is important for catching non-target build regressions.

## Test/Build Signals
Valid configuration signals include `PCH_GBE=m` or `PCH_GBE=y` automatically selecting MII, PCH PTP clock, and PTP classifier support. Build tests should cover at least one target architecture and `COMPILE_TEST`, and should confirm the linked object includes PHY, ethtool, parameter, and main driver sources.
