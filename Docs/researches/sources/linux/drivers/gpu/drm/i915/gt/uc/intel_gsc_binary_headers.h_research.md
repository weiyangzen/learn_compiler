# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_gsc_binary_headers.h

## Purpose
This header describes the binary headers used to parse Intel GSC firmware images and extract firmware/security version information.

## Important APIs/Data Structures
It defines packed structures for `intel_gsc_version`, `intel_gsc_partition`, `intel_gsc_layout_pointers`, `intel_gsc_bpdt_header`, `intel_gsc_bpdt_entry`, `intel_gsc_cpd_header_v2`, `intel_gsc_cpd_entry`, and `intel_gsc_manifest_header`. Signature and marker macros identify BPDT, GSC RBE, CPD, and CPD entry offset fields.

## Control Flow
There is no executable flow. Parser code walks layout pointers to the boot partition, scans BPDT entries for the RBE subpartition, scans CPD entries for `RBEP.man`, and reads manifest version fields.

## Dependencies
It includes Linux types and relies on packed layout matching firmware binary format.

## Integration Points
`intel_gsc_fw_get_binary_info()` consumes these structures while validating and selecting GSC firmware files.

## Risks
All offsets and sizes are untrusted binary data until validated. Packed structure drift or incorrect marker constants would break firmware parsing and may reject valid firmware or accept malformed images.

## Test/Build Signals
Build signal is successful parser compilation. Runtime signal is a parsed GSC release version and security version, or clear `-ENODATA`/`-EINVAL` diagnostics for malformed images.
