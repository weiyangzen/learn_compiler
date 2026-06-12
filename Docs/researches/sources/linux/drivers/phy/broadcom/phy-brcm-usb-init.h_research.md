# Research: sources/linux/drivers/phy/broadcom/phy-brcm-usb-init.h

## Purpose
This header defines the shared contract between the Broadcom USB PHY platform driver and the chip-specific initialization implementation. It names controller modes and register banks, provides endian-aware register access wrappers, declares the init operation table, and exposes the chip initializer entry points.

## Important APIs/data structures
The key types are `enum brcmusb_reg_sel`, `struct brcm_usb_init_ops`, and `struct brcm_usb_init_params`. `struct brcm_usb_init_params` carries mapped register bases, IPP/IOC polarity, supported and selected port modes, Broadcom family/product IDs, family-specific bit maps, the operation table, optional PI arbiter syscon regmap, and wake state. The header declares `brcm_usb_dvr_init_74110()`, `brcm_usb_dvr_init_4908()`, `brcm_usb_dvr_init_7445()`, `brcm_usb_dvr_init_7216()`, and `brcm_usb_dvr_init_7211b0()`. Inline APIs such as `brcm_usb_init_common()`, `brcm_usb_init_eohci()`, `brcm_usb_uninit_xhci()`, `brcm_usb_get_dual_select()`, and `brcm_usb_set_dual_select()` safely dispatch optional ops.

## Control flow
The platform driver fills `struct brcm_usb_init_params`, selects an initializer based on compatible data, and then uses the inline wrappers throughout probe, PHY init/exit, sysfs updates, and PM paths. Register access flows through `brcm_usb_readl()` and `brcm_usb_writel()`, which use raw I/O on big-endian MIPS and relaxed little-endian I/O otherwise. The set/unset helpers perform read-modify-write operations on masks, and operation wrappers call a hook only when the selected `ops` table supplies it.

## Dependencies
The header depends on `<linux/regmap.h>` for `struct regmap` and on kernel I/O/config symbols used by the inline accessors. It expects register-offset macros such as `USB_CTRL_*` and `USB_XHCI_GBL_*` to be defined by the implementation file before macro use, because this header provides token-pasting register access macros rather than standalone offsets.

## Integration points
This is the local ABI between `phy-brcm-usb.c` and the Broadcom-specific init files. It also mediates integration with syscon via `syscon_piarbctl`, the generic PHY framework through the caller's PHY ops, and SoC-specific code through family/product IDs and device-tree-derived register maps.

## Risks
The register macros are compile-time token concatenations, so any mismatch between macro names in the C files and this header produces build failures or wrong accessors. The inline op wrappers assume `ini->ops` is non-NULL; probe must always call the relevant `brcm_usb_dvr_init_*()` before any wrapper. Endian handling is architecture-sensitive, especially for MIPS big-endian systems where normal relaxed accessors would be wrong.

## Test/build signals
Compile-time signals include successful inclusion from both the platform driver and init implementation and resolution of all declared `brcm_usb_dvr_init_*()` functions for enabled objects. Runtime signals are correct register access on big-endian MIPS and non-MIPS platforms, valid PHY init/uninit dispatch through populated ops, and correct DRD mode reporting via `brcm_usb_get_dual_select()`.
