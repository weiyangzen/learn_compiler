# Research: sources/linux/drivers/net/ethernet/cadence/Makefile

## Purpose

This Makefile maps the Cadence Ethernet Kconfig symbols to kernel objects. It builds the core MACB/GEM driver as `macb.o`, conditionally folds PTP support into that object, and builds the PCI wrapper as a separate module/object.

## Important APIs/Data Structures

- `macb-y := macb_main.o` defines the mandatory object list for the composite `macb.o`.
- `macb-y += macb_ptp.o` is guarded by `CONFIG_MACB_USE_HWSTAMP=y`, making PTP timestamping part of the core driver only for built-in hardware timestamp configurations.
- `obj-$(CONFIG_MACB) += macb.o` connects the core driver to the `MACB` Kconfig symbol.
- `obj-$(CONFIG_MACB_PCI) += macb_pci.o` connects the PCI wrapper to the `MACB_PCI` Kconfig symbol.

## Control Flow

Kbuild evaluates the `CONFIG_MACB_USE_HWSTAMP` conditional first to decide whether `macb_ptp.o` participates in the composite object. It then emits `macb.o` when `CONFIG_MACB` is enabled and emits `macb_pci.o` when `CONFIG_MACB_PCI` is enabled.

## Dependencies

This file depends on Kconfig to enforce prerequisites such as DMA, common clocks, phylink, PCI, and PTP. It also depends on the source-level split where `macb_main.c` owns the platform driver and weak/no-op PTP integration is supplied by `macb.h` when timestamping is disabled.

## Integration Points

The `macb` composite object contains the platform driver registered by `module_platform_driver(macb_driver)` in `macb_main.c`. When present, `macb_ptp.o` supplies `gem_ptp_init`, `gem_ptp_remove`, `gem_get_hwtst`, and `gem_set_hwtst` referenced through the PTP hooks declared in `macb.h`. `macb_pci.o` is independent at module granularity but depends at runtime on the platform driver name `macb`.

## Risks

The timestamping object is included only for `CONFIG_MACB_USE_HWSTAMP=y`, not merely when `CONFIG_PTP_1588_CLOCK_OPTIONAL` exists, so any direct references outside guarded blocks would break non-PTP builds. The PCI wrapper being separate means packaging or module autoload tests must account for both `macb` and `macb_pci`.

## Test/Build Signals

Useful build signals are the presence of `drivers/net/ethernet/cadence/macb.o` for `CONFIG_MACB`, `drivers/net/ethernet/cadence/macb_ptp.o` only with `CONFIG_MACB_USE_HWSTAMP=y`, and `drivers/net/ethernet/cadence/macb_pci.o` only with `CONFIG_MACB_PCI`. A module build should produce module names matching the Kconfig help text: `macb` and `macb_pci`.
