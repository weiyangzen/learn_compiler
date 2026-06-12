# Research: sources/linux/sound/hda/core/intel-nhlt.c

## Purpose
`intel-nhlt.c` parses Intel NHLT ACPI audio tables for DMIC geometry, SSP endpoint masks, SSP MCLK selection, endpoint-specific binary blobs, and SSP device type lookup.

## Important APIs/Data Structures
Exports include `intel_nhlt_init()`, `intel_nhlt_free()`, `intel_nhlt_get_dmic_geo()`, `intel_nhlt_has_endpoint_type()`, `intel_nhlt_ssp_endpoint_mask()`, `intel_nhlt_ssp_mclk_mask()`, `intel_nhlt_get_endpoint_blob()`, and `intel_nhlt_ssp_device_type()`. It walks `struct nhlt_acpi_table`, `struct nhlt_endpoint`, `struct nhlt_fmt`, `struct nhlt_fmt_cfg`, and `struct nhlt_specific_cfg`.

## Control Flow
Initialization obtains the ACPI NHLT table and returns a table pointer that must be released with `intel_nhlt_free()`. Most helpers iterate `nhlt->desc` by adding each endpoint's `length`. DMIC geometry checks endpoint link type and array config, while endpoint-blob lookup first matches bus/link/direction/device type and then selects an exact channel/rate/bit-depth format. SSP MCLK parsing interprets several blob versions and validates that exactly one MCLK is represented.

## Dependencies
The file depends on ACPI table access and NHLT structure definitions from `sound/intel-nhlt.h` and `acpi/nhlt.h`. It uses device logging and kernel bit helpers.

## Integration Points
Intel DSP and machine-driver selection code uses these helpers to determine whether DMICs, SSP/I2S codecs, or Bluetooth endpoints exist and to retrieve firmware-supplied hardware configuration blobs for SOF/SST drivers.

## Risks
The parser trusts endpoint lengths and config sizes after limited validation; malformed firmware tables can return `NULL`, `0`, or `-EINVAL`. DMIC 32-bit formats intentionally ignore valid-bits differences for known firmware variance. MCLK parsing requires a single consistent clock and fails if multiple bits are set.

## Test/Build Signals
Build coverage comes from Intel HDA/SOF/SST support. Runtime signals include warnings for missing NHLT, debug logs of endpoints and formats, successful retrieval of blobs for expected SSP/DMIC configurations, and correct DMIC count reporting.
