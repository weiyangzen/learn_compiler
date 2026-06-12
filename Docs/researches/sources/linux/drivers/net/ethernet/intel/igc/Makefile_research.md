# Research: sources/linux/drivers/net/ethernet/intel/igc/Makefile

## Purpose
This Makefile defines the build composition for the Intel I225/I226 `igc` 2.5G Ethernet driver. It connects `CONFIG_IGC` to the `igc.o` driver object and includes optional LED support when `CONFIG_IGC_LEDS` is enabled.

## Important APIs/Data Structures
The key Kbuild variables are `obj-$(CONFIG_IGC)`, `igc-y`, and `igc-$(CONFIG_IGC_LEDS)`. The core object list includes main netdev logic, MAC, I225-specific support, base hardware support, NVM, PHY, diagnostics, ethtool, PTP, register dump, TSN, and XDP code. The optional object is `igc_leds.o`.

## Control Flow
There is no runtime control flow. During kernel build, Kbuild links the listed objects into `igc.o` when `CONFIG_IGC` is selected and appends LED support conditionally.

## Dependencies
The file depends on Kbuild and configuration symbols `CONFIG_IGC` and `CONFIG_IGC_LEDS`. Its object list must align with symbols referenced across the `igc` driver, such as `igc_base_info`, ethtool ops, PTP functions, TSN functions, XDP support, and optional LED functions.

## Integration Points
This is the build-system integration point for the `igc` driver in the Intel Ethernet subtree. It ensures the base files researched in this group, `igc_base.c` and `igc_base.h`, are linked with the rest of the driver.

## Risks
Missing an object from `igc-y` would produce unresolved symbols or disabled runtime features. Optional LED linkage must remain conditional or builds without LED support could fail. The object list also signals feature coupling: base hardware initialization is not standalone and depends on MAC, PHY, NVM, netdev, PTP, TSN, and XDP modules.

## Test/Build Signals
The primary signal is a kernel build with `CONFIG_IGC=m` or `CONFIG_IGC=y`, plus a second build with `CONFIG_IGC_LEDS` toggled. Successful linkage of `igc.o` confirms that all listed components provide their expected symbols.
