# Research: sources/linux/drivers/mtd/nand/raw/nand_base.c

## Purpose

`nand_base.c` is the generic raw NAND core for the Linux MTD stack. It supplies the common target selection, command-operation helpers, page/OOB read and write paths, erase path, bad-block marker handling, ID detection, ECC setup, device-tree parsing, interface timing selection, MTD callback wiring, scan/cleanup lifecycle, and exported helpers consumed by raw NAND controller and manufacturer drivers.

## Important APIs/Data Structures

- `struct nand_chip`, `struct nand_device`, `struct mtd_info`, `struct nand_memory_organization`, and `struct nand_ecc_ctrl` are the central state carriers updated during detection and scan.
- Exported operation helpers include `nand_read_page_op`, `nand_read_param_page_op`, `nand_change_read_column_op`, `nand_read_oob_op`, `nand_prog_page_begin_op`, `nand_prog_page_end_op`, `nand_prog_page_op`, `nand_change_write_column_op`, `nand_readid_op`, `nand_status_op`, `nand_exit_status_op`, `nand_erase_op`, `nand_set_features_op`, `nand_get_features_op`, `nand_reset_op`, and `nand_read_data_op`.
- Exported utility/setup helpers include `nand_select_target`, `nand_deselect_target`, `nand_extract_bits`, `nand_decode_ext_id`, `nand_soft_waitrdy`, `nand_gpio_waitrdy`, `nand_choose_best_sdr_timings`, `nand_choose_best_nvddr_timings`, `nand_ecc_choose_conf`, `rawnand_dt_parse_gpio_cs`, `nand_scan_with_ids`, and `nand_cleanup`.
- `dist3_pairing_scheme` implements a distance-3 paired-page scheme used by some MLC devices, notably through Hynix integration.
- `rawnand_ops` adapts generic `nand_ops` callbacks to raw NAND erase, markbad, and isbad logic.

## Control Flow

The high-level probe path enters `nand_scan_with_ids()`, which calls `nand_scan_ident()`, optional controller `attach_chip`, and then `nand_scan_tail()`.

`nand_scan_ident()` initializes defaults, parses device-tree hints, loops over candidate chip selects, and calls `nand_detect()`. Detection resets and selects the first target, reads the ID twice for stability, identifies the manufacturer through `nand_get_manufacturer_desc()`, tries full-ID table matches, ONFI, JEDEC, legacy table matches, or manufacturer-specific extended-ID decoding, then computes shifts, bad-block marker position, geometry, and reporting fields.

`nand_scan_tail()` allocates buffers, invokes manufacturer `init`, selects OOB layout, installs ECC operation callbacks based on the configured ECC engine, propagates ECC metadata to MTD and generic NAND layers, initializes subpage support and `nanddev`, wires MTD callbacks, chooses and applies the fastest compatible interface timings for every target, discovers secure regions, and finally builds the bad-block table unless `NAND_SKIP_BBTSCAN` is set.

Runtime MTD callbacks (`nand_read_oob`, `nand_write_oob`, `nand_erase`, `nand_block_isbad`, `nand_block_markbad`, suspend/resume/lock/unlock/shutdown) acquire the chip/controller where needed, validate offsets, block access to secure regions, select targets, and delegate to page/OOB/ECC helpers or bad-block-table helpers.

## Dependencies

- Depends on the Linux MTD raw NAND interfaces exposed through `<linux/mtd/rawnand.h>` and local declarations in `internals.h`.
- Calls ONFI and JEDEC detection helpers, manufacturer ops, legacy command helpers, ECC implementations, OOB layout helpers, `nanddev_*` generic NAND APIs, device-tree APIs, GPIO helpers, and MTD read/write/erase APIs.
- Integrates with `nand_ids.c` for static chip and manufacturer descriptors and with `nand_bbt.c` for bad-block table creation and updates.

## Integration Points

- Controller drivers provide `exec_op`, legacy command functions, controller ops, ECC callbacks/caps, and interface negotiation callbacks consumed here.
- Manufacturer drivers plug in through `struct nand_manufacturer_ops` callbacks: `detect`, `init`, `cleanup`, `choose_interface_config`, and ONFI parameter fixups.
- The MTD layer receives concrete `_read_oob`, `_write_oob`, `_erase`, `_sync`, `_block_isbad`, `_block_markbad`, power-management, lock, and panic-write callbacks from `nand_scan_tail()`.
- Device-tree properties such as bus width, ECC mode/algo/placement, boot medium, on-flash BBT, ECC maximization, and secure regions steer scan behavior.

## Risks

- Detection is sensitive to ID-byte interpretation, bus-width mismatches, and incomplete manufacturer-specific decode paths; a wrong geometry corrupts all later offset and BBT calculations.
- ECC setup has many combinations of engine type, placement, algorithm, controller caps, and chip requirements; too-weak or oversized ECC is warned or rejected late in scan.
- Secure-region checks must be consistently applied to read/write/erase paths to avoid touching firmware-protected ranges.
- Continuous-read support is probed dynamically and disabled for on-die ECC and non-core page helpers, so controller-specific helpers may miss an optimization.
- Cleanup spans allocations from detection, manufacturer init, ECC init, BBT setup, `nanddev_init`, and controller attach; error paths must preserve ordering to avoid leaks or stale callbacks.

## Test/Build Signals

- Compile coverage should include `drivers/mtd/nand/raw/` with controller drivers that use both `exec_op` and legacy callbacks.
- Probe logs from `nand_detect()` should show stable manufacturer/chip IDs, expected model, size, page size, erase size, OOB size, and SLC/MLC classification.
- ECC warnings about weak ECC, invalid ECC mode, ECC total exceeding OOB, or missing on-die callbacks indicate configuration or controller integration problems.
- Runtime validation should exercise page reads/writes, raw OOB reads/writes, subpage access, erase, bad-block marking, secure-region denial, suspend/resume, and panic write paths.
- BBT scan results from `nand_create_bbt()` are an important downstream signal that geometry, OOB layout, and bad-block marker options were configured coherently.
