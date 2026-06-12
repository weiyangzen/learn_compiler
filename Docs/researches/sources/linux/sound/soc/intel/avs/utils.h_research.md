# Research: sources/linux/sound/soc/intel/avs/utils.h

## Purpose
`utils.h` declares small AVS machine-driver helper types and inline functions for interpreting ACPI machine SSP/TDM configuration. It also exposes a global naming compatibility flag and a format macro for SSP/TDM-aware names.

## Important APIs/data structures
- `extern bool obsolete_card_names` controls component/DAI naming compatibility in `pcm.c`.
- `struct avs_mach_pdata` stores an HDA codec pointer, optional TDM bitmaps, DMIC codec name, and an obsolete-name flag.
- Inline helpers:
  - `avs_mach_singular_ssp()` checks whether exactly one I2S link is selected.
  - `avs_mach_ssp_port()` returns the first selected SSP port.
  - `avs_mach_singular_tdm()` checks whether a port has zero/one selected TDM slot.
  - `avs_mach_ssp_tdm()` returns the first selected TDM slot or zero.
  - `avs_mach_get_ssp_tdm()` validates a singular SSP/TDM setup and returns both values.
- `AVS_STRING_FMT()` builds format arguments for names that may include `SSP:TDM`.

## Control flow
- The inline helpers read `snd_soc_acpi_mach->mach_params.i2s_link_mask` and optional `avs_mach_pdata->tdms` bitmaps.
- `avs_mach_get_ssp_tdm()` emits device errors and returns `-EINVAL` when the machine configuration is not singular.

## Dependencies
- Includes `<sound/soc-acpi.h>`.
- Refers to `struct hda_codec` and `struct device` through transitive declarations in the AVS/HDA build context.
- Uses kernel bit helpers such as `hweight_long()` and `__ffs()`.

## Integration points
- `topology.c` uses these helpers to decide when topology names and routes can be dynamically formatted for a specific SSP/TDM instance.
- `pcm.c` uses `obsolete_card_names` and `avs_mach_pdata` for component registration and HDA codec integration.
- Machine drivers populate `mach->pdata` with codec/TDM data consumed here.

## Risks
- `avs_mach_ssp_port()` and `avs_mach_ssp_tdm()` assume the corresponding singular checks have already passed; calling them on empty masks would be invalid.
- Missing or malformed `mach->pdata` can break TDM helper assumptions.
- Dynamic naming is intentionally limited to singular configurations; multi-SSP/TDM boards need explicit topology names.

## Test/build signals
- Build coverage should include HDA and non-HDA machine configurations that use `avs_mach_pdata`.
- Runtime topology load on single-SSP boards should show dynamic name substitution; multi-SSP boards should preserve literal topology names.
- Negative tests should confirm invalid SSP/TDM configurations return `-EINVAL` through `avs_mach_get_ssp_tdm()`.
