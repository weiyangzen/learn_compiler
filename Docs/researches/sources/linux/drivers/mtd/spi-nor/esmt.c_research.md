# Research: sources/linux/drivers/mtd/spi-nor/esmt.c

## Purpose

`esmt.c` registers static metadata for ESMT F25L/F25LQ SPI NOR devices. It is a table-only manufacturer file that lets the core recognize parts and initialize legacy capabilities and software-protection behavior.

## Important APIs/Data Structures

- `esmt_nor_parts[]` defines `f25l32pa`, `f25l32qa-2s`, and `f25l64qa`.
- All entries use `SNOR_ID()` and fixed sizes.
- `flags` declare block locking support; `f25l32pa` also declares volatile software write-protection bits with `SPI_NOR_SWP_IS_VOLATILE`.
- `no_sfdp_flags = SECT_4K` advertises uniform 4 KiB erase for all listed parts.
- `spi_nor_esmt` exports the manufacturer descriptor with no fixup hooks.

## Control Flow

There are no local functions. The core matches IDs or names, copies the selected static metadata into `nor->info`, initializes default/no-SFDP parameters, and translates `SPI_NOR_HAS_LOCK` and `SPI_NOR_SWP_IS_VOLATILE` into runtime flags during late init. Locking ops are installed by the common locking code when the runtime lock flag is present.

## Dependencies

The file depends on `linux/mtd/spi-nor.h` and `core.h` for table definitions, flags, and manufacturer export. Its behavior is completed by `core.c` and the locking module, which interpret the flags.

## Integration Points

- Participates in `core.c` manufacturer matching through `spi_nor_esmt`.
- Locking flags integrate with `spi_nor_init_default_locking_ops()` and `spi_nor_set_mtd_locking_ops()`.
- Volatile software protection can trigger unlock-at-probe behavior when configured by `CONFIG_MTD_SPI_NOR_SWP_DISABLE_ON_VOLATILE`.

## Risks

- Lock flag correctness matters: false positives expose MTD lock/unlock operations that may write incompatible status bits.
- Volatile software-protection marking affects whether the core unlocks the flash at startup under specific configs.
- Missing dual/quad capability flags mean these parts stay on conservative read paths unless SFDP or future fixups supply more data.

## Test/Build Signals

- Build should resolve `spi_nor_esmt` from `core.c`.
- Probe logs and debugfs should show lock flags and 4 KiB erase support for these IDs.
- MTD lock/unlock and erase tests are important for `f25l32pa` because volatile protection can change power-on behavior.
