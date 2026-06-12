# Research: sources/linux/drivers/mtd/nand/raw/nand_toshiba.c

## Purpose

`nand_toshiba.c` implements Toshiba raw NAND manufacturer detection and initialization. It decodes Toshiba SLC ECC requirements and OOB sizing, supports BENAND on-die ECC behavior, installs model-specific timing callbacks, enables scrambling/pairing for selected MLC parts, and sets Toshiba bad-block-marker conventions.

## Important APIs/Data Structures

- `toshiba_nand_decode_id()` is the manufacturer detect hook.
- `toshiba_nand_init()` is the manufacturer init hook.
- `toshiba_nand_benand_init()` installs BENAND on-die ECC callbacks.
- `toshiba_nand_benand_read_eccstatus_op()` issues the Toshiba ECC status read command `0x7A` through `exec_op`.
- Model-specific init helpers include `tc58teg5dclta00_init()`, `tc58nvg0s3e_init()`, and `th58nvg2s3hbai4_init()`.
- `toshiba_nand_manuf_ops` exports detect and init hooks.

## Control Flow

Detection first calls `nand_decode_ext_id()`. For six-byte SLC IDs, it adjusts raw 24 nm SLC OOB size when the BENAND bit is absent, and maps ID byte 6 process bits to ECC requirements of 1, 4, or 8 bits per 512 bytes. Initialization sets first- and second-page bad-block markers for SLC devices.

If a SLC device uses `NAND_ECC_ENGINE_TYPE_ON_DIE` and ID byte 5 marks BENAND, `toshiba_nand_benand_init()` replaces ECC callbacks. BENAND reads perform raw page or subpage reads, then call `toshiba_nand_benand_eccstatus()`, which prefers the extended ECC status command and falls back to normal status bits if unavailable.

Model-specific branches adjust interface timing selection: TC58TEG5DCLTA00 starts from ONFI SDR mode 5 and enables scrambling plus distance-3 pairing; TC58NVG0S3E starts from mode 2; TH58NVG2S3HBAI4 and TH58NVG3S0HBAI4 start from mode 4 and patch individual timing values before negotiation.

## Dependencies

The file depends on raw NAND internals, ONFI timing helpers, MTD OOB layout and pairing APIs, and the controller `exec_op` interface for BENAND ECC status reads. It calls `nand_read_page_raw()`, `nand_read_page_op()`, `nand_status_op()`, `nand_exec_op()`, `onfi_fill_interface_config()`, `nand_choose_best_sdr_timings()`, and `mtd_set_pairing_scheme()`.

## Integration Points

The hooks are invoked by the raw NAND manufacturer table. BENAND behavior integrates with the generic ECC engine through `chip->ecc` callbacks and `mtd->ecc_stats`. Model timing callbacks integrate with the raw NAND interface setup flow, while pairing and scrambling options inform upper MTD/NAND layers about paired-page behavior and data randomization needs.

## Risks

BENAND status handling depends on `exec_op`; controllers without it fall back to coarser status-bit interpretation. The extended status buffer is sized for eight ECC steps, so the code assumes BENAND step count does not exceed that constant. Model-specific string matching must stay aligned with real part names. Raw-page callbacks are marked unsupported for BENAND, which is correct for mandatory internal ECC but limits diagnostics and raw tools.

## Test/Build Signals

Build signal is successful registration of `toshiba_nand_manuf_ops`. Runtime signals include decoded ECC requirements on six-byte SLC IDs, correct OOB size for raw 24 nm SLC, BENAND reads updating corrected or failed ECC statistics, model-specific interface timing negotiation completing, and pairing scheme exposure for TC58TEG5DCLTA00.
