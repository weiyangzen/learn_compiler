# Research: sources/linux/include/sound/intel-nhlt.h

## Purpose
This header describes Intel NHLT ACPI table data used by audio drivers and declares helpers for parsing endpoints, formats, microphone geometry, SSP masks, and endpoint blobs.

## Important APIs/Data Structures
Key enums are `nhlt_link_type` and `nhlt_device_type`. Packed table structures include `wav_fmt`, `wav_fmt_ext`, `nhlt_specific_cfg`, `nhlt_fmt_cfg`, `nhlt_fmt`, `nhlt_endpoint`, `nhlt_acpi_table`, `nhlt_resource_desc`, and DMIC array config structures. Helpers include `intel_nhlt_init`, `intel_nhlt_free`, `intel_nhlt_get_dmic_geo`, `intel_nhlt_has_endpoint_type`, `intel_nhlt_ssp_endpoint_mask`, `intel_nhlt_ssp_mclk_mask`, `intel_nhlt_get_endpoint_blob`, and `intel_nhlt_ssp_device_type`.

## Control Flow
An Intel audio driver obtains the NHLT table with `intel_nhlt_init`, queries endpoint capabilities and topology, pulls matching endpoint blobs by bus, format, rate, direction, and device type, then frees the table at teardown. If ACPI or NHLT support is disabled, stubs return NULL, false, zero, or `-EINVAL`.

## Dependencies
The header includes Linux ACPI definitions and requires `CONFIG_ACPI` plus `CONFIG_SND_INTEL_NHLT` for real helper implementations. The packed structs mirror ACPI binary table layout.

## Integration Points
Intel DSP, HDA, SOF, SST, and machine-driver selection code use NHLT data to configure DMIC arrays, SSP links, formats, clocks, and vendor-specific topology blobs.

## Risks
Packed flexible-array parsing is sensitive to malformed firmware lengths. Endpoint matching must account for sample size, channel count, rate, direction, and virtual bus ID. Disabled stubs can cause drivers to fall back to reduced topology.

## Test/Build Signals
Build signals are ACPI/NHLT enabled and disabled configurations. Runtime signals include correct DMIC geometry, SSP endpoint masks, endpoint blob selection, and robust handling of missing or malformed NHLT tables.
