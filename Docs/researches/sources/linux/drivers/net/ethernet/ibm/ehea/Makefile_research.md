# Research: sources/linux/drivers/net/ethernet/ibm/ehea/Makefile

## Purpose

This Makefile defines the eHEA Ethernet driver module composition. It groups the main netdev logic, hypervisor call layer, queue/memory registration layer, and ethtool support into a single `ehea` module or built-in object.

## Important APIs/Data Structures

- `ehea-y = ehea_main.o ehea_phyp.o ehea_qmr.o ehea_ethtool.o` lists the objects linked into the eHEA driver.
- `obj-$(CONFIG_EHEA) += ehea.o` attaches the composite object to the kbuild graph when `CONFIG_EHEA` is enabled.

## Control Flow

Kbuild sees `ehea.o` as a composite target. When `CONFIG_EHEA=y`, the listed objects are linked into the kernel image; when `CONFIG_EHEA=m`, they are linked into `ehea.ko`; when disabled, none of these files are compiled from this directory.

## Dependencies

This file depends on `CONFIG_EHEA` from the parent IBM Kconfig and on the four source files listed in `ehea-y`. Those source files share internal headers such as `ehea.h`, `ehea_phyp.h`, `ehea_qmr.h`, and `ehea_hw.h`.

## Integration Points

The parent `sources/linux/drivers/net/ethernet/ibm/Makefile` enters this directory through `obj-$(CONFIG_EHEA) += ehea/`. The module initialization and exit functions live in `ehea_main.o`; the other objects provide support symbols consumed within the composite module.

## Risks

Dropping one object from `ehea-y` produces unresolved internal symbols, for example missing hypervisor wrappers, queue/memory APIs, or ethtool setup. Adding order-sensitive initialization to non-main objects would be misleading because this Makefile only controls link composition, not runtime startup order beyond normal module init sections.

## Test/Build Signals

A direct build signal is successful `CONFIG_EHEA=m` compilation producing an `ehea.ko` containing all four object files. Link failures involving `ehea_h_*`, `ehea_create_qp`, or `ehea_set_ethtool_ops` would indicate this composition was broken.
