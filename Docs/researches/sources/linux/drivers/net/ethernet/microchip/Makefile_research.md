# Research: sources/linux/drivers/net/ethernet/microchip/Makefile

## Purpose

This Makefile maps Microchip Ethernet Kconfig symbols to object files and subdirectories. It controls which Microchip network drivers are compiled into the kernel or as modules.

## Important APIs/Data Structures

- `obj-$(CONFIG_ENC28J60) += enc28j60.o` builds the ENC28J60 SPI Ethernet driver.
- `obj-$(CONFIG_ENCX24J600) += encx24j600.o encx24j600-regmap.o` builds the ENCX24J600 main driver together with the regmap helper in the assigned subset.
- `obj-$(CONFIG_LAN743X) += lan743x.o` declares the LAN743X composite object.
- `lan743x-objs := lan743x_main.o lan743x_ethtool.o lan743x_ptp.o` lists the components linked into `lan743x.o`.
- Subdirectory object entries dispatch to `lan865x/`, `lan966x/`, `sparx5/`, `vcap/`, and `fdma/` based on their configuration symbols.

## Control Flow

Kbuild evaluates each `obj-$()` expression using the resolved configuration. If a symbol is `y`, its object is linked into the built-in kernel object for this directory. If it is `m`, its object is built as a module. Composite objects such as `lan743x.o` are formed from the listed `*-objs` members before final linking. Subdirectory entries hand off to nested Makefiles.

## Dependencies

This file depends on the configuration symbols defined in the Microchip Kconfig files and their parent Kconfig hierarchy. It also assumes matching source files exist for each object: `enc28j60.c`, `encx24j600.c`, `encx24j600-regmap.c`, and the LAN743X component files. For this work item, the direct integration with `enc28j60.c` and `encx24j600-regmap.c` is the relevant build dependency.

## Integration Points

The file is consumed by the Linux Kbuild system from the Microchip Ethernet directory. Its `CONFIG_ENCX24J600` line integrates the regmap helper with the ENCX24J600 module, so exported helper symbols in `encx24j600-regmap.c` are built alongside the main driver. The `CONFIG_ENC28J60` line is the build entry point for the standalone ENC28J60 SPI driver.

## Risks

- If `CONFIG_ENCX24J600` is enabled but either `encx24j600.o` or `encx24j600-regmap.o` is missing or fails to compile, the module cannot link.
- Composite LAN743X object membership must stay aligned with source file names; stale entries would surface as Kbuild missing-target failures.
- Subdirectory symbols rely on matching nested directories and Makefiles outside this assigned subset.

## Test/Build Signals

- Enabling `CONFIG_ENC28J60` should compile `enc28j60.o`.
- Enabling `CONFIG_ENCX24J600` should compile and link both `encx24j600.o` and `encx24j600-regmap.o`.
- Enabling `CONFIG_LAN743X` should produce the composite `lan743x.o` from its three member objects.
- A kernel `make M=drivers/net/ethernet/microchip` build with selected symbols is the direct validation path.
