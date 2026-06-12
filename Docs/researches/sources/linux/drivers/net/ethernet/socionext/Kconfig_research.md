# Research: sources/linux/drivers/net/ethernet/socionext/Kconfig

## Purpose
This Kconfig file declares the Socionext Ethernet driver menu and the build-time configuration symbols for Socionext AVE and NETSEC Ethernet controllers.

## Important APIs/Data Structures
- `NET_VENDOR_SOCIONEXT` is the vendor menu gate. It defaults to `y` and controls whether Socionext-specific Ethernet choices are shown.
- `SNI_AVE` is a tristate option for Socionext UniPhier AVE gigabit MACs. It depends on `ARCH_UNIPHIER || COMPILE_TEST`, `OF`, and `HAS_IOMEM`, and selects `MFD_SYSCON` and `PHYLIB`.
- `SNI_NETSEC` is a tristate option for SynQuacer NETSEC gigabit Ethernet. It depends on `ARCH_SYNQUACER || COMPILE_TEST` and `OF`, and selects `PHYLIB`, `PAGE_POOL`, and `MII`.

## Control Flow
Kconfig evaluation first exposes the vendor gate. If enabled, the two per-driver tristate symbols become available when their architecture, device-tree, and I/O-memory requirements are satisfied. The chosen symbols are then consumed by the local Makefile to decide whether to build `sni_ave.o` and/or `netsec.o`.

## Dependencies
- Kernel Kconfig symbols for architecture selection, Open Firmware support, I/O memory, PHYLIB, page-pool networking support, and MII helpers.
- The local Makefile consumes `CONFIG_SNI_AVE` and `CONFIG_SNI_NETSEC`.

## Integration Points
- Integrates Socionext Ethernet support into the wider Linux networking driver configuration hierarchy.
- `SNI_NETSEC` directly enables the source file `sources/linux/drivers/net/ethernet/socionext/netsec.c` through the Makefile.
- `COMPILE_TEST` allows broader build coverage outside target Socionext architectures.

## Risks
- Missing selected dependencies would surface as compile or link failures in the drivers.
- `SNI_NETSEC` depends on `OF` even though the driver also has ACPI probing code; that configuration choice limits when the driver is offered.
- Changing the vendor gate default or dependencies affects discoverability and compile-test coverage.

## Test/Build Signals
- `make menuconfig` or equivalent should show Socionext driver options when dependencies are satisfied.
- Build signals are object inclusion for `CONFIG_SNI_AVE=m/y` and `CONFIG_SNI_NETSEC=m/y`, plus successful compile-test builds when architecture-specific dependencies are abstracted.
