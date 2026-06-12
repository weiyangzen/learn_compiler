# Research: sources/linux/drivers/mtd/nand/raw/nand_hynix.c

## Purpose

`nand_hynix.c` implements Hynix-specific raw NAND detection, initialization, read-retry setup, OOB/ECC/scrambling requirement extraction, model-specific timing/pairing fixes, and ONFI parameter fixups.

## Important APIs/Data Structures

- `struct hynix_nand` stores manufacturer-private state, currently read-retry metadata.
- `struct hynix_read_retry` describes register count, register addresses, and per-mode values for Hynix read-retry.
- `struct hynix_read_retry_otp` describes how to enter/read an OTP area containing read-retry values.
- `hynix_nand_decode_id()` is the manufacturer `detect` hook.
- `hynix_nand_init()` and `hynix_nand_cleanup()` manage private state and optional read-retry setup.
- `hynix_fixup_onfi_param_page()` patches invalid ONFI SDR timing bits.
- `hynix_nand_manuf_ops` publishes `.detect`, `.init`, `.cleanup`, and `.fixup_onfi_param_page`.

## Control Flow

Detection starts in `hynix_nand_decode_id()`. SLC or short-ID devices fall back to generic `nand_decode_ext_id()`. For modern non-SLC devices it derives page size and erase size from Hynix ID bytes, checks whether a JEDEC ID string is exposed at read-ID address `0x40`, then extracts OOB size, ECC requirements, and scrambling requirements through Hynix-specific helpers.

Initialization in `hynix_nand_init()` sets bad-block marker locations: last page for non-SLC, first and second pages for SLC. It allocates `struct hynix_nand` as manufacturer data, applies model-specific hooks for `H27UCG8T2ATR-BC` interface timing and `H27UCG8T2ETR-BC` scrambling/pairing, and initializes read-retry support.

Read-retry setup uses Hynix private commands `0x36` and `0x16` to enter and apply parameter mode. For supported 1xnm MLC chips, `hynix_nand_rr_init()` reads OTP data, uses majority voting across repeated values to recover mode/register tables, installs `chip->ops.setup_read_retry`, and sets `chip->read_retries`.

Cleanup frees read-retry tables and manufacturer-private state. ONFI fixup forcibly sets SDR timing mode bit 0 for chips that report an invalid zero mask.

## Dependencies

- Uses raw NAND operation helpers such as `nand_readid_op()`, `nand_exec_op()`, `nand_reset_op()`, and `nand_read_page_op()`, plus legacy command/write-byte fallbacks.
- Depends on `nanddev_get_memorg()`, `nanddev_set_ecc_requirements()`, `nanddev_bits_per_cell()`, `nand_set_manufacturer_data()`, and `nand_get_manufacturer_data()`.
- Uses `onfi_fill_interface_config()`, `nand_choose_best_sdr_timings()`, `mtd_set_pairing_scheme()`, and the `dist3_pairing_scheme` exported by `nand_base.c`.
- Consumes model strings and full-ID entries from `nand_ids.c`.

## Integration Points

- Hynix manufacturer ops are selected through the Hynix descriptor in `nand_ids.c`.
- ECC requirements flow into the core ECC selection and warnings in `nand_base.c`.
- Scrambling options affect controller expectations for parts that need data randomization.
- Read-retry integration plugs into the generic NAND retry mechanism through `chip->ops.setup_read_retry` and `chip->read_retries`.
- Pairing scheme setup affects upper-layer handling of paired pages for specific MLC parts.

## Risks

- OTP read-retry recovery is fragile by nature; if majority voting fails, read-retry setup aborts and initialization unwinds manufacturer private data.
- The loop over read-retry OTP layouts appears intended to try multiple descriptors, so descriptor selection should be reviewed carefully when changing this path.
- Hynix ID decoding has separate JEDEC-ID and non-JEDEC-ID encodings for OOB size, ECC strength, and process generation; mixing them would produce wrong ECC or scrambling policy.
- Model-string checks must stay aligned with detected model naming from ID tables/parameter pages.
- Raw private command sequences must work with both `exec_op` controllers and legacy controllers.

## Test/Build Signals

- Build should cover both modern `exec_op` and legacy raw NAND controller paths.
- Probe logs should show expected geometry, OOB size, ECC requirement, and scrambling option for known Hynix SLC, MLC, and TLC parts.
- Read-retry tests need hardware or emulation that exposes the OTP area and supports Hynix parameter commands; verify `chip->read_retries` and retry-mode changes.
- ONFI Hynix parts with zero SDR timing masks should scan successfully after parameter-page fixup.
- Paired-page behavior for `H27UCG8T2ETR-BC` should expose the distance-3 pairing scheme through MTD.
