# Research: sources/linux/drivers/net/ethernet/calxeda/Makefile

## Purpose

This Makefile maps the Calxeda XGMAC Kconfig option to its driver object. It contains a single object rule for the Calxeda Ethernet directory.

## Important APIs/Data Structures

- `obj-$(CONFIG_NET_CALXEDA_XGMAC) += xgmac.o` is the sole build rule.
- The rule produces either a built-in object or module participation according to the `NET_CALXEDA_XGMAC` tristate value.

## Control Flow

Kbuild evaluates `CONFIG_NET_CALXEDA_XGMAC`. If it is disabled, no object from this directory is built. If it is built-in, `xgmac.o` is linked into the built-in kernel objects. If it is modular, `xgmac.o` participates in the generated module.

## Dependencies

This Makefile relies on `Kconfig` to enforce `HAS_IOMEM`, `ARCH_HIGHBANK || COMPILE_TEST`, and `CRC32` selection. It assumes the implementation file is named `xgmac.c` in the same directory, though that source file is outside this work item.

## Integration Points

The build rule is the bridge from `NET_CALXEDA_XGMAC` to the Calxeda XGMAC driver implementation. It integrates with the parent networking Makefile that descends into vendor Ethernet directories and with module generation for tristate network drivers.

## Risks

Because this file has only one rule, any split of `xgmac.c` into multiple compilation units would require updating the Makefile. If the Kconfig symbol name changes without updating this rule, the driver would silently stop building.

## Test/Build Signals

The primary signal is whether enabling `CONFIG_NET_CALXEDA_XGMAC` emits `xgmac.o` or a module for the Calxeda driver. Disabling the symbol should produce no Calxeda Ethernet object. Compile-test builds are useful because the Kconfig intentionally permits non-Highbank compilation when `COMPILE_TEST` is set.
