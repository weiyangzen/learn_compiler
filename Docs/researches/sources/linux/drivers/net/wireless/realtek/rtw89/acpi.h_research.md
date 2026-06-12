# Research: sources/linux/drivers/net/wireless/realtek/rtw89/acpi.h

## Purpose

`acpi.h` defines the Realtek rtw89 driver's ACPI-facing data contracts. It describes DSM function IDs, regulatory/policy payloads, RTAG antenna-gain results, and static/dynamic/geographic SAR table layouts consumed by ACPI evaluation helpers. The file is a pure interface header: it declares packed firmware/BIOS data formats and public evaluation functions, while the parsing and validation logic live outside this file.

## Important APIs/Data Structures

- `struct rtw89_acpi_data` is a variable-length buffer wrapper using `len` and a counted flexible array.
- `enum rtw89_acpi_dsm_func` names DSM function IDs for band support, 6 GHz disable/block policies, TAS enablement, UNII-4 support, 6 GHz SP/VLP support, and regulatory-rule enablement.
- Policy structures include `rtw89_acpi_policy_6ghz`, `rtw89_acpi_policy_6ghz_sp`, `rtw89_acpi_policy_6ghz_vlp`, `rtw89_acpi_policy_tas`, and `rtw89_acpi_policy_reg_rules`. They are packed ACPI blobs with signatures/revisions, country masks, and override/configuration bytes.
- `struct rtw89_acpi_dsm_result` is a union wrapper for DSM return values. It can hold a scalar byte or one of several heap-allocated policy pointers; the comment marks the policy pointer case as caller-owned.
- `struct rtw89_acpi_rtag_result` carries an RTAG signature/revision, little-endian regulatory domain, and per-chain/per-subband antenna gain table sized by core constants.
- SAR layouts distinguish HP and RT client IDs (`RTW89_ACPI_SAR_CID_HP`, `RTW89_ACPI_SAR_CID_RT`), legacy vs 6 GHz-capable revisions, standard vs small antenna counts, and geographic regulatory domains.
- `struct rtw89_acpi_sar_recognition` binds a SAR identifier to optional geographic handlers and function pointers for RF-path mapping, value normalization, and loading into `struct rtw89_sar_entry_from_acpi`.
- `struct rtw89_acpi_geo_sar_handler` exposes a `data_size` plus a `load` callback for translating geographic SAR content by `enum rtw89_regulation_type`.
- Public APIs are `rtw89_acpi_sar_get_subband()`, `rtw89_acpi_sar_subband_to_band()`, `rtw89_acpi_evaluate_dsm()`, `rtw89_acpi_evaluate_rtag()`, `rtw89_acpi_evaluate_sar()`, and `rtw89_acpi_evaluate_dynamic_sar_indicator()`.

## Control Flow

This header does not implement executable control flow. It encodes the expected flow by type shape:

1. Callers evaluate a specific DSM function through `rtw89_acpi_evaluate_dsm()` and inspect `rtw89_acpi_dsm_result` according to the requested function ID.
2. SAR evaluation uses fixed ACPI method names (`WRDS`, `RWRD`, `RWSI`, `RWGS`) and table headers (`rtw89_acpi_static_sar_hdr`, `rtw89_acpi_dynamic_sar_hdr`) to select a `rtw89_acpi_sar_recognition`.
3. Recognition callbacks normalize raw ACPI bytes and load them into driver SAR entries, optionally using a geographic handler for region-specific deltas.
4. Regulatory consumers can map center frequency to ACPI SAR subband and then back to an rtw89 hardware band.

## Dependencies

- Includes `core.h`, which supplies core enums, forward declarations, and constants such as `RTW89_ANT_GAIN_CHAIN_NUM`, `RTW89_ANT_GAIN_SUBBAND_NR`, ACPI SAR subband counts, `enum rtw89_rf_path`, `enum rtw89_band`, and SAR config/entry structures.
- Uses Linux kernel integer and endian types (`u8`, `u32`, `s8`, `s16`, `__le16`, `__le32`) and kernel macros such as `BIT()`, `BUILD_BUG_ON_ZERO`, `U8_MAX`, `__packed`, and `__counted_by`.
- The public prototypes depend on the wider rtw89 device model through `struct rtw89_dev` and on regulatory typing through `enum rtw89_regulation_type`.

## Integration Points

- ACPI parsing code consumes the structure definitions to evaluate platform DSM and SAR methods without hard-coding blob offsets in callers.
- Regulatory and SAR modules use the policy enums and SAR loaders to translate platform limits into driver SAR entries.
- RTAG handling integrates with antenna gain logic through `rtw89_acpi_rtag_result`.
- 6 GHz, UNII-4, TAS, and regulatory rule policy structures provide platform override inputs for channel/regulatory decisions elsewhere in the driver.

## Risks

- The packed structures mirror BIOS/ACPI binary layouts; any field order, size, or revision mismatch can silently corrupt policy interpretation.
- Variable-length structures (`country_list[]`, SAR `content[]`) rely on external length validation. Incorrect bounds checking in implementations would expose over-read or malformed-policy risks.
- `rtw89_acpi_dsm_result` mixes scalar and pointer results. Callers must know which union member is valid and must free allocated policy results when required.
- Size macros cap SAR/geographic SAR content at `U8_MAX`; future ACPI table growth can fail compile-time assertions or require ABI changes.
- Country-code policies accept two-byte alpha2 values and the special `EU` token; consumers need exact matching semantics to avoid unintended allow/block behavior.

## Test/Build Signals

- This header should compile in any rtw89 translation unit that includes it through `core.h`; type and macro drift will show up as normal kernel C compile failures.
- `BUILD_BUG_ON_ZERO` in SAR size macros provides compile-time coverage for oversized SAR structures.
- Useful runtime validation signals are ACPI method evaluation failures, malformed signature/revision handling, SAR subband mapping errors, and regulatory behavior changes for 6 GHz/UNII-4/TAS configurations.
- There are no unit tests or selftests in this file; confidence comes from building the rtw89 driver and exercising ACPI DSM, RTAG, static SAR, dynamic SAR, and geographic SAR paths on ACPI-enabled hardware.
