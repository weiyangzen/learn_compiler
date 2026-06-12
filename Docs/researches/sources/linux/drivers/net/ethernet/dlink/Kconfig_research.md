# Research: sources/linux/drivers/net/ethernet/dlink/Kconfig

## Purpose
`Kconfig` defines the configuration menu for D-Link-related Ethernet drivers. It gates the vendor menu on PCI support and exposes driver symbols for DL2000/TC902x/IP1000A Gigabit devices and Sundance Alta devices, including an optional MMIO mode for Sundance.

## Important APIs/Data Structures
The main symbols are `NET_VENDOR_DLINK`, `DL2K`, `SUNDANCE`, and `SUNDANCE_MMIO`. `NET_VENDOR_DLINK` is a boolean vendor-menu switch with default `y` and `depends on PCI`. `DL2K` and `SUNDANCE` are tristate driver symbols. `SUNDANCE_MMIO` is a boolean option dependent on `SUNDANCE`.

The dependency and select relationships are the key data: `DL2K` depends on PCI and selects `CRC32`; `SUNDANCE` depends on PCI and selects `CRC32` and `MII`; `SUNDANCE_MMIO` depends on `SUNDANCE`.

## Control Flow
Kconfig evaluation first exposes `NET_VENDOR_DLINK` when PCI is available. If enabled, the nested `if NET_VENDOR_DLINK` block presents `DL2K`, `SUNDANCE`, and `SUNDANCE_MMIO`. Selecting `DL2K` or `SUNDANCE` as built-in or module drives object inclusion through the matching Makefile. Selecting `SUNDANCE_MMIO` changes the Sundance driver's I/O mode at compile time.

## Dependencies
This file depends on the kernel Kconfig language and upstream symbols `PCI`, `CRC32`, and `MII`. It does not directly include source files; its output symbols are consumed by build files and driver C preprocessor logic.

## Integration Points
`sources/linux/drivers/net/ethernet/dlink/Makefile` consumes `CONFIG_DL2K` and `CONFIG_SUNDANCE` to build `dl2k.o` and `sundance.o`. The help text documents module names and hardware families, giving users and build systems the intended mapping from config symbol to driver.

## Risks
Because `NET_VENDOR_DLINK` only controls menu visibility, disabling it skips driver questions rather than directly disabling a linked object by itself. `SUNDANCE_MMIO` help warns that MMIO should not be enabled by default because PIO avoids bugs on certain chips; changing defaults could regress hardware. Selected dependencies must remain accurate or driver builds can fail due to missing CRC32 or MII support.

## Test/Build Signals
Build signals are `.config` entries for `CONFIG_NET_VENDOR_DLINK`, `CONFIG_DL2K`, `CONFIG_SUNDANCE`, and `CONFIG_SUNDANCE_MMIO`. Expected object outcomes are `dl2k.o` for `DL2K=m/y` and `sundance.o` for `SUNDANCE=m/y`. Configuration tests should verify PCI-disabled visibility, module versus built-in choices, selected dependency propagation, and the Sundance MMIO option visibility only when Sundance is enabled.
