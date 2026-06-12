# Research: sources/linux/drivers/mtd/nand/onenand/Makefile

## Purpose

This Makefile selects OneNAND core and board/controller-specific objects based on OneNAND Kconfig symbols.

## Important APIs/Data Structures

- `obj-$(CONFIG_MTD_ONENAND) += onenand.o` builds the composite OneNAND core object.
- `onenand-objs = onenand_base.o onenand_bbt.o` defines the core composition.
- `obj-$(CONFIG_MTD_ONENAND_GENERIC) += generic.o` builds generic platform-device glue.
- `obj-$(CONFIG_MTD_ONENAND_OMAP2) += onenand_omap2.o` builds OMAP controller support.
- `obj-$(CONFIG_MTD_ONENAND_SAMSUNG) += onenand_samsung.o` builds Samsung controller support.

## Control Flow

- Kbuild links `onenand_base.o` and `onenand_bbt.o` into `onenand.o` whenever OneNAND support is enabled.
- Board/controller objects are built independently according to their tristate symbols.
- The parent NAND Makefile always descends into this directory, but object emission depends on the symbols above.

## Dependencies

- Consumes symbols defined in `drivers/mtd/nand/onenand/Kconfig`.
- Depends on Kbuild composite-object semantics.
- The controller-specific source files are outside this work item except for `generic.c`.

## Integration Points

- `generic.o` provides the platform driver named `onenand-flash`.
- Controller-specific drivers rely on the common OneNAND core object.
- Built modules must resolve OneNAND core symbols provided by `onenand.o`.

## Risks

- Enabling a glue driver without `MTD_ONENAND` core support would be invalid, but Kconfig nesting prevents that.
- Module/built-in combinations need normal Kbuild dependency handling to ensure glue drivers can call core OneNAND APIs.
- This Makefile does not encode hardware dependencies; Kconfig is the authoritative guard.

## Test/Build Signals

- Build signal: `CONFIG_MTD_ONENAND=m` should produce the OneNAND core module from `onenand_base.o` and `onenand_bbt.o`.
- Glue signal: enabling `MTD_ONENAND_GENERIC` should build `generic.o`.
- Coverage signal: OMAP and Samsung object selection should match their Kconfig symbols exactly.
