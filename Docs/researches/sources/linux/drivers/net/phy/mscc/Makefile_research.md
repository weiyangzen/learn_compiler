# Research: sources/linux/drivers/net/phy/mscc/Makefile

## Purpose

This Makefile defines how the Microsemi/Microchip VSC85xx PHY driver object is built from the MSCC subdirectory. It selects the base driver objects and conditionally adds MACsec and PTP support objects based on kernel configuration.

## Important APIs/Data Structures

- `obj-$(CONFIG_MICROSEMI_PHY) := mscc.o` creates the composite module or built-in object when the Microsemi PHY driver is enabled.
- `mscc-objs := mscc_main.o` and `mscc-objs += mscc_serdes.o` are the mandatory object list.
- `ifdef CONFIG_MACSEC` adds `mscc_macsec.o`.
- `ifdef CONFIG_NETWORK_PHY_TIMESTAMPING` adds `mscc_ptp.o`.

## Control Flow

Kbuild evaluates `CONFIG_MICROSEMI_PHY` first to decide whether `mscc.o` participates in the build. It then composes `mscc.o` from mandatory main and SERDES objects, with optional feature objects included only when their configuration symbols are enabled.

## Dependencies

The file depends on Kbuild's composite-object rules and the kernel configuration symbols `CONFIG_MICROSEMI_PHY`, `CONFIG_MACSEC`, and `CONFIG_NETWORK_PHY_TIMESTAMPING`.

## Integration Points

The conditional object list matches the optional declarations and stubs in `mscc.h`: MACsec functions come from `mscc_macsec.o`, timestamping functions come from `mscc_ptp.o`, and the main driver can call those names regardless of feature configuration.

## Risks

Using plain `ifdef CONFIG_MACSEC` and `ifdef CONFIG_NETWORK_PHY_TIMESTAMPING` means the optional objects are tied to whether the symbols are defined in the Kbuild environment. If `mscc_main.o` references optional functions without matching stubs, disabled configurations would fail to link. Any new MSCC feature source needs to be added here or it will not be built.

## Test/Build Signals

Build signals are successful `mscc.o` composition in four relevant configurations: base only, MACsec enabled, timestamping enabled, and both optional features enabled. Link errors against `vsc8584_*` optional functions would indicate a Makefile/header-stub mismatch.
