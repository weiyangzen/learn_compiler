# Research: sources/linux/drivers/mtd/nand/raw/gpmi-nand/Makefile

## Purpose
This Makefile connects the i.MX GPMI NAND driver directory to the kernel build. It builds `gpmi-nand.o` when `CONFIG_MTD_NAND_GPMI_NAND` is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_MTD_NAND_GPMI_NAND) += gpmi-nand.o`: the only build rule, mapping the Kconfig symbol to the driver object.

## Control Flow
There is no runtime control flow. During Kbuild evaluation, the object is included only when the configuration symbol expands to `y` or `m`.

## Dependencies
- Kbuild infrastructure and the `CONFIG_MTD_NAND_GPMI_NAND` Kconfig option defined outside this file.
- `gpmi-nand.c` and its local headers in the same directory.

## Integration Points
- Integrates the GPMI NAND platform driver with the raw NAND driver build.
- Module or built-in selection follows the parent Kconfig setting.

## Risks
- Any future split into multiple objects must update this rule or the driver will silently omit code.
- A missing or renamed `gpmi-nand.c` would break the Kbuild target.

## Test/Build Signals
- `CONFIG_MTD_NAND_GPMI_NAND=y` should link the driver into the kernel image.
- `CONFIG_MTD_NAND_GPMI_NAND=m` should produce a loadable module object.
- `CONFIG_MTD_NAND_GPMI_NAND=n` should skip this directory object.
