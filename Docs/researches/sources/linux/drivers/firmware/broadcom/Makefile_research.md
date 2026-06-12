# Research: sources/linux/drivers/firmware/broadcom/Makefile

## Purpose
This Makefile connects the Broadcom firmware Kconfig symbols to their C object files. It is the directory-level build glue for the three Broadcom firmware helpers.

## Important APIs/Data Structures
No runtime APIs or data structures are defined here. The important build mappings are:
- `obj-$(CONFIG_BCM47XX_NVRAM) += bcm47xx_nvram.o`
- `obj-$(CONFIG_BCM47XX_SPROM) += bcm47xx_sprom.o`
- `obj-$(CONFIG_TEE_BNXT_FW) += tee_bnxt_fw.o`

## Control Flow
Kbuild expands each `obj-*` assignment according to the corresponding config value. Bool `y` includes the object in built-in firmware objects; tristate `m` for `TEE_BNXT_FW` builds it as a module. Disabled symbols omit the object.

## Dependencies
The Makefile depends on the Kconfig symbols in `sources/linux/drivers/firmware/broadcom/Kconfig`. Source-level dependencies such as OP-TEE, MTD, ssb, and bcma are not declared here; they are encoded in Kconfig and C preprocessor conditionals.

## Integration Points
This file integrates the Broadcom directory into the parent firmware build. It determines whether exported symbols from `bcm47xx_nvram.c`, `bcm47xx_sprom.c`, and `tee_bnxt_fw.c` are compiled into the kernel or module set.

## Risks
The mappings are simple, so the main risk is configuration drift: any new Broadcom firmware helper added to Kconfig would need a corresponding object mapping. Because `TEE_BNXT_FW` is tristate, consumers must be link-compatible with either built-in or module construction.

## Test/Build Signals
Build validation is straightforward: enabling each config symbol should compile its matching object. `CONFIG_TEE_BNXT_FW=m` should produce a module object, while the bool NVRAM/SPROM options should only appear in built-in object lists when enabled.
