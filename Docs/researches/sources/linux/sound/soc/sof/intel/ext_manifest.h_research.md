# Research: sources/linux/sound/soc/sof/intel/ext_manifest.h

## Purpose
This header defines Intel cAVS-specific extended manifest platform configuration data. The data is stored outside the signed firmware region and carries Intel-specific metadata such as clock profile and mailbox size information.

## Important APIs/Data Structures
`enum sof_cavs_config_elem_type` defines supported token identifiers: empty, cAVS LPRO/HPRO clock configuration, outbox size, and inbox size. `struct sof_ext_man_cavs_config_data` wraps a generic `sof_ext_man_elem_header` followed by a flexible array of `struct sof_config_elem` entries.

## Control Flow
The header has no runtime control flow. Runtime parsing is performed by HDA loader code that receives a generic extended manifest element header, casts it to `sof_ext_man_cavs_config_data`, iterates the `elems[]` array, and consumes token/value pairs.

## Dependencies
The header includes `<sound/sof/ext_manifest.h>` for the generic extended manifest header and config element definitions. It is tied to firmware image layout and the parser in the HDA loader.

## Integration Points
`hda_dsp_ext_man_get_cavs_config_data()` consumes this structure to update `struct sof_intel_hda_dev` fields such as `clk_config_lpro`. The common HDA ops table uses that parser through its `parse_platform_ext_manifest` callback.

## Risks
The structure is packed and firmware-facing, so field order, token values, and element sizing are ABI-sensitive. The flexible array count is derived from element size at runtime, so malformed headers can produce incorrect iteration unless validated carefully.

## Test/Build Signals
Build signals are successful compilation of HDA loader code that includes this header. Runtime signals include parsing valid extended manifest platform config elements without `cavs config data is inconsistent` errors and logging the expected LPRO/HPRO clock configuration.
