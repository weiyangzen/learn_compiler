# Research: sources/linux/drivers/mtd/nand/raw/nand_bbt.c

## Purpose

`nand_bbt.c` implements bad-block table support for raw NAND. It can build an in-memory BBT by scanning factory bad-block markers, find/read flash-resident BBTs, reconcile mirrored/versioned tables, create or update flash BBTs, reserve BBT storage regions, and answer block-is-bad, block-is-reserved, and markbad requests for the raw NAND core.

## Important APIs/Data Structures

- The in-memory table is `chip->bbt`, using two bits per eraseblock with internal states `BBT_BLOCK_GOOD`, `BBT_BLOCK_WORN`, `BBT_BLOCK_RESERVED`, and `BBT_BLOCK_FACTORY_BAD`.
- `struct nand_bbt_descr` describes both BBT storage tables and bad-block marker scan patterns. Key fields include `options`, `offs`, `len`, `veroffs`, `maxblocks`, `pattern`, `pages`, `version`, and `reserved_block_code`.
- Static default descriptors include `bbt_main_descr`, `bbt_mirror_descr`, `bbt_main_no_oob_descr`, and `bbt_mirror_no_oob_descr`.
- Public entry points are `nand_create_bbt()`, `nand_isreserved_bbt()`, `nand_isbad_bbt()`, and `nand_markbad_bbt()`.
- Internal helpers such as `bbt_get_entry()`, `bbt_mark_entry()`, `scan_block_fast()`, `create_bbt()`, `search_bbt()`, `read_bbt()`, `write_bbt()`, `check_create()`, and `mark_bbt_region()` implement the lifecycle.

## Control Flow

`nand_create_bbt()` selects flash-backed descriptors when `NAND_BBT_USE_FLASH` is set, chooses OOB or no-OOB marker placement, creates a default bad-block-marker scan descriptor if needed, and calls `nand_scan_bbt()`.

`nand_scan_bbt()` allocates the two-bit-per-block in-memory table. Without a flash table descriptor it scans all blocks through `nand_memory_bbt()`. With flash descriptors it verifies descriptor sanity, allocates an eraseblock-sized temporary buffer, searches or reads the primary and mirror tables, reconciles/create/updates them via `check_create()`, and marks BBT storage blocks reserved.

When no valid flash table exists, `create_bbt()` scans eraseblocks by reading OOB bad-block marker locations through `scan_block_fast()`, marks factory-bad blocks in memory, and records MTD bad-block statistics. When a flash table must be written, `write_bbt()` selects a valid storage block, serializes the in-memory table with the configured bit width and marker/version layout, erases the target BBT block, and writes data/OOB.

At runtime, `nand_isbad_bbt()` decodes a block entry and treats worn, factory-bad, and normally reserved blocks as unavailable. `nand_markbad_bbt()` marks the in-memory entry worn and updates flash BBTs when enabled.

## Dependencies

- Uses MTD APIs including `mtd_read`, `mtd_read_oob`, `mtd_write_oob`, `mtd_is_eccerr`, `mtd_is_bitflip`, and bad-block statistics.
- Calls raw NAND helpers from `nand_base.c`, including `nand_bbm_get_next_page()`, `nand_get_data_buf()`, and `nand_erase_nand()`.
- Relies on geometry fields initialized by the core: `mtd->size`, `mtd->writesize`, `mtd->oobsize`, `chip->bbt_erase_shift`, `chip->page_shift`, target count, and target size.
- Consumes option bits such as `NAND_BBT_USE_FLASH`, `NAND_BBT_NO_OOB`, `NAND_BBT_NO_OOB_BBM`, `NAND_BBT_PERCHIP`, `NAND_BBT_VERSION`, `NAND_BBT_CREATE`, `NAND_BBT_WRITE`, `NAND_BBT_LASTBLOCK`, `NAND_BBT_ABSPAGE`, and `NAND_BBT_SAVECONTENT`.

## Integration Points

- `nand_scan_tail()` invokes `nand_create_bbt()` after ECC, OOB layout, interface timing, and MTD callbacks are initialized, because BBT scanning may issue normal MTD reads.
- `nand_base.c` calls `nand_isbad_bbt()`, `nand_isreserved_bbt()`, and `nand_markbad_bbt()` from MTD block operations and generic NAND ops.
- Manufacturer and board code influence scanning through `chip->options` and `chip->bbt_options`, especially marker page selection, OOB marker suppression, and flash-backed BBT use.
- Flash BBT descriptors may be controller/vendor supplied through `chip->bbt_td`, `chip->bbt_md`, or `chip->badblock_pattern`.

## Risks

- The flash and memory BBT encodings differ: flash uses erased bits as good, while memory uses `00b` as good. Conversion bugs can invert or lose bad-block state.
- `NAND_BBT_NO_OOB` is only valid with flash-backed BBT; descriptor validation intentionally `BUG_ON`s impossible combinations.
- BBT block selection must avoid blocks already bad or occupied by a mirror table; failure can leave no space for table updates.
- ECC errors while reading BBTs invalidate tables and trigger retries/rebuilds; bitflips may force scrubbing writes.
- Marking BBT storage regions reserved changes in-memory state and can trigger flash BBT updates when reserved-block codes are persisted.

## Test/Build Signals

- Probe logs should report whether bad-block tables were found, created, written, or missing for each chip.
- Tests should cover RAM-only BBTs, flash-backed mirrored/versioned BBTs, `NAND_BBT_NO_OOB` layouts, per-chip tables, absolute-page descriptors, and worn-block updates.
- Error injection around BBT read ECC errors, corrected bitflips, erase failure, and write failure should confirm table invalidation, scrubbing, and bad BBT block replacement.
- Runtime MTD block-isbad and markbad operations should update `mtd->ecc_stats.badblocks`/`bbtblocks` consistently and preserve reserved BBT regions.
