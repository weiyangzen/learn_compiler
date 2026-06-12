# Research: sources/linux/drivers/mtd/nand/Makefile

## Purpose

This Makefile maps NAND Kconfig symbols to the generic NAND core, ECC engine objects, and NAND family subdirectories.

## Important APIs/Data Structures

- `nandcore-objs := core.o bbt.o` defines the base objects for the generic NAND framework.
- `obj-$(CONFIG_MTD_NAND_CORE) += nandcore.o` builds the core aggregate.
- `nandcore-$(CONFIG_MTD_NAND_ECC) += ecc.o` conditionally adds generic ECC abstraction support into `nandcore.o`.
- Software and Macronix ECC objects are also appended to `nandcore.o` with `nandcore-$(...)`.
- MediaTek and Realtek ECC engines are built as independent objects via `obj-$(...)`.
- `obj-y += onenand/ raw/ spi/` always descends into the family subdirectories.

## Control Flow

- When `CONFIG_MTD_NAND_CORE` is enabled, `core.o` and `bbt.o` are linked into `nandcore.o`.
- When generic ECC is enabled, `ecc.o` joins the same aggregate.
- Software Hamming, software BCH, and Macronix ECC are linked into the core aggregate when configured.
- MediaTek and Realtek ECC are emitted as separate built-in or module objects according to their tristate symbols.
- Kbuild recursively evaluates OneNAND, raw NAND, and SPI-NAND subdirectories.

## Dependencies

- Consumes symbols from `drivers/mtd/nand/Kconfig`.
- Depends on Kbuild composite-object semantics for `nandcore-objs` and `nandcore-y`.
- Subdirectory Makefiles provide family-specific object selection.

## Integration Points

- Exported symbols from `core.o`, `bbt.o`, and `ecc.o` form the common framework used by raw and SPI NAND drivers.
- Hardware ECC engines that register with the generic ECC registry must be built in a way compatible with their consumers.
- Recursive `obj-y` keeps subdirectory option parsing active even when no object inside is selected.

## Risks

- Linking some ECC engines into `nandcore.o` and others as separate objects means module dependencies and symbol availability can differ by engine.
- Missing `CONFIG_MTD_NAND_ECC` prevents `ecc.o` from being linked even if code expects generic ECC helpers.
- Recursive subdirectories can hide build failures in family-specific Makefiles not visible from this file alone.

## Test/Build Signals

- Build signal: `CONFIG_MTD_NAND_CORE=m` should produce `nandcore.ko` containing `core.o` and `bbt.o`.
- ECC signal: enabling Hamming, BCH, or MXIC should add the corresponding object to `nandcore.o`; enabling MediaTek or Realtek should create separate objects/modules.
- Dependency signal: `make drivers/mtd/nand/` should also traverse `onenand`, `raw`, and `spi`.
