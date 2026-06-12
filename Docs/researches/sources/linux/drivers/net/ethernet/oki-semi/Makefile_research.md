# Research: sources/linux/drivers/net/ethernet/oki-semi/Makefile

## Purpose
This Makefile connects the OKI Semiconductor Ethernet vendor directory to the PCH Gigabit Ethernet driver subdirectory.

## Important APIs/Data Structures
The only build rule is `obj-$(CONFIG_PCH_GBE) += pch_gbe/`. It uses the kernel kbuild convention where the object list is conditional on a Kconfig symbol.

## Control Flow
During kbuild, enabling `CONFIG_PCH_GBE` causes kbuild to descend into `pch_gbe/`. If the symbol is unset, no OKI driver objects are built from this directory.

## Dependencies
This file depends on the `CONFIG_PCH_GBE` symbol defined in `pch_gbe/Kconfig` and on kbuild directory traversal semantics.

## Integration Points
It bridges the vendor-level directory to `sources/linux/drivers/net/ethernet/oki-semi/pch_gbe/Makefile`, where the individual object files are combined into the `pch_gbe` module or built-in object.

## Risks
Any rename of the nested directory or Kconfig symbol must be mirrored here. The top-level vendor symbol `NET_VENDOR_OKI` does not appear directly in this Makefile; it only controls whether the driver symbol can be selected in configuration.

## Test/Build Signals
With `CONFIG_PCH_GBE=m`, kbuild should descend into `pch_gbe/` and produce a module. With `CONFIG_PCH_GBE=y`, it should link the driver built-in. With the symbol unset, this Makefile contributes no objects.
