# Research: sources/linux/drivers/mtd/nand/raw/nand_micron.c

## Purpose

`nand_micron.c` provides Micron-specific raw NAND manufacturer behavior. It configures read retry from Micron ONFI vendor data, sets bad-block-marker conventions, detects and drives Micron on-die ECC, installs Micron-specific OOB layouts and page I/O callbacks, and fixes malformed ONFI revision fields on affected parts.

## Important APIs/Data Structures

- `struct nand_onfi_vendor_micron` maps Micron vendor ONFI data, including read-retry and OTP-related fields.
- `struct micron_on_die_ecc` tracks whether on-die ECC is forced, enabled, and whether a raw comparison buffer is allocated.
- `struct micron_nand` is attached with `nand_set_manufacturer_data()`.
- `micron_nand_init()` and `micron_nand_cleanup()` are the manufacturer lifecycle hooks.
- `micron_supports_on_die_ecc()` probes support by toggling ONFI on-die ECC and reading ID byte state.
- `micron_nand_read_page_on_die_ecc()` and `micron_nand_write_page_on_die_ecc()` replace ECC page callbacks when on-die ECC is selected.
- OOB layout ops are split between 4-bit and 8-bit on-die ECC cases.

## Control Flow

Initialization allocates manufacturer data, parses Micron ONFI data, marks Micron bad-block-marker placement, and probes whether on-die ECC is unsupported, supported and switchable, or mandatory. If the NAND core selected `NAND_ECC_ENGINE_TYPE_ON_DIE`, the hook validates support, marks forced ECC when mandatory, allocates a raw page buffer for 4-bit ECC, installs the correct OOB layout, fills `chip->ecc` geometry and callbacks, and disables raw page access when ECC cannot be disabled.

The on-die ECC read path enables the feature, starts a page read, captures status, reads data and optional OOB using either data-in or change-column operations depending on controller support, interprets Micron status bits, then disables ECC. For 4-bit ECC, a rewrite-recommended status triggers a raw reread with ECC disabled and compares corrected and raw data/OOB bytes to count bitflips. For 8-bit ECC, status bits provide a coarse corrected-error estimate.

Cleanup frees the raw comparison buffer and manufacturer data. ONFI parameter fixup treats a zero revision field as ONFI 1.0 for known-bad Micron parameter pages.

## Dependencies

The file depends on raw NAND internals, ONFI SET/GET FEATURES, NAND ID reads, MTD ECC statistics, OOB layout APIs, and kernel allocation helpers. It uses generic raw NAND page helpers such as `nand_read_page_op()`, `nand_write_page_raw()`, `nand_read_data_op()`, `nand_change_read_column_op()`, `nand_status_op()`, `nand_readid_op()`, and raw-page not-supported stubs.

## Integration Points

The file integrates through `micron_nand_manuf_ops`, whose `init`, `cleanup`, and `fixup_onfi_param_page` entries are invoked by the generic raw NAND detection flow. Controllers must implement enough SET/GET FEATURES and page data operations for on-die ECC to be switched and for status/data reads to complete. MTD users see the result as normal corrected/failed ECC statistics and an OOB layout that reserves bytes according to Micron on-die ECC behavior.

## Risks

Mandatory on-die ECC is rejected unless the NAND core selected on-die ECC, so board configuration must match hardware state left by boot firmware. The 4-bit bitflip-count path temporarily disables on-die ECC and rereads the page raw; controllers that cannot perform the needed raw access will surface errors. Status interpretation for 8-bit ECC is approximate by design. If `micron_supports_on_die_ecc()` fails after enabling ECC but before disabling it, a subsequent path may observe unexpected device state.

## Test/Build Signals

Build signals include successful compilation of `micron_nand_manuf_ops` and the OOB layout callbacks. Runtime signals include successful `nand_scan()` with Micron ONFI devices, correct rejection messages for unsupported or mandatory on-die ECC combinations, `mtd->ecc_stats.corrected` and `failed` updates during injected bitflips, and absence of leaks across `micron_nand_cleanup()` after scan failure or module/device removal.
