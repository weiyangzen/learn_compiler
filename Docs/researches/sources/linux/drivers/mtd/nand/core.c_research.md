# Research: sources/linux/drivers/mtd/nand/core.c

## Purpose

This file implements the generic NAND framework core: erased-page bitflip checks, bad/reserved block helpers, generic erase and max-bad-block MTD helpers, ECC engine selection and lifecycle, and base `nand_device` initialization/cleanup.

## Important APIs/Data Structures

- `nand_check_erased_ecc_chunk` verifies that data, ECC, and optional OOB bytes are still effectively erased within a bitflip threshold.
- `nanddev_isbad`, `nanddev_markbad`, and `nanddev_isreserved` provide generic bad-block and reserved-block handling around the in-memory BBT.
- `nanddev_mtd_erase` and `nanddev_mtd_max_bad_blocks` are generic MTD operation helpers for NAND drivers.
- `nanddev_ecc_engine_init` and `nanddev_ecc_engine_cleanup` select, configure, and release a NAND ECC engine.
- `nanddev_init` initializes the NAND/Mtd geometry and BBT; `nanddev_cleanup` frees BBT state.
- Key structures are `struct nand_device`, `struct nand_memory_organization`, `struct nand_ops`, `struct nand_pos`, and `struct mtd_info`.

## Control Flow

- Erased-chunk checking counts zero bits across data, ECC, and optional OOB buffers; if the total remains below the threshold it normalizes affected buffers back to `0xff`.
- Bad-block checks use the BBT when available, lazily querying `nand->ops->isbad` for unknown entries and caching the result.
- Marking bad first avoids duplicate work if already bad, then calls `nand->ops->markbad`, updates the BBT entry to worn, calls `nanddev_bbt_update`, and increments MTD bad-block stats on success.
- `nanddev_mtd_erase` converts the requested byte range to NAND positions and erases each eraseblock unless it is bad or reserved.
- ECC initialization reads device-tree/user configuration, falls back to defaults, obtains a software, on-die, or on-host engine, initializes the engine context, and warns if the configured strength is below NAND requirements.
- `nanddev_init` validates mandatory operations and memory-organization fields, derives row-conversion shifts, fills core `mtd_info` geometry, and initializes the BBT.

## Dependencies

- Depends on generic NAND headers and helpers declared in `<linux/mtd/nand.h>`.
- Uses BBT helpers from `bbt.c` and ECC helpers from `ecc.c`.
- Low-level NAND implementations must provide `erase`, `markbad`, and `isbad` operations.
- Uses MTD core fields such as `mtd->ecc_stats`, `mtd->writesize`, `mtd->erasesize`, `mtd->oobsize`, and `mtd->size`.

## Integration Points

- Raw NAND and SPI-NAND controllers can use these helpers to avoid duplicating bad-block, erase, and ECC setup logic.
- ECC engines selected by device tree or defaults plug in through `nand->ecc.engine->ops`.
- The MTD layer receives geometry and capabilities from `nanddev_init`.
- Expert-analysis mode can bypass bad-block checks through `mtd_check_expert_analysis_mode`.

## Risks

- ECC engine selection must handle `-EPROBE_DEFER` correctly for on-host hardware engines.
- The strength check compares density and absolute correction strength; missing requirement data causes it to pass by default.
- BBT status is lazy and in-memory unless a future `nanddev_bbt_update` persists it.
- The source snapshot contains a duplicated `if (!ret)` in `nanddev_markbad`, which should be treated as a build-risk signal for this copy.

## Test/Build Signals

- Build signal: exported symbols from this file should link as part of `nandcore.o`.
- Geometry signal: `nanddev_init` should reject incomplete `nand_ops` or memory organization and fill MTD geometry for valid devices.
- ECC signal: software, on-die, and on-host engine selection paths should be tested, including probe deferral.
- Erase signal: attempts to erase bad or reserved blocks should fail with `-EIO` and set `einfo->fail_addr`.
