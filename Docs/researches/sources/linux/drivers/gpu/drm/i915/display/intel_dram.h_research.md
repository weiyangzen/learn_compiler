# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dram.h

## Purpose
`intel_dram.h` defines the public DRAM information model for i915 display code and declares detection/query helpers.

## Important APIs/data structures
`struct dram_info` contains `enum intel_dram_type`, FSB and memory frequencies, channel count, QGV and PSF GV point counts, `ecc_impacting_de_bw`, `symmetric_memory`, and `has_16gb_dimms`. Declared functions are `intel_dram_detect()`, `intel_fsb_freq()`, `intel_mem_freq()`, `intel_dram_info()`, and `intel_dram_type_str()`.

## Control flow
During display initialization, `intel_dram_detect()` populates `display->dram.info`. Later display logic calls `intel_dram_info()` or the frequency helpers to inspect memory characteristics. String conversion is available for diagnostics.

## Dependencies
The header includes Linux integer types and forward-declares `struct intel_display`. It deliberately avoids register or platform headers.

## Integration points
The data structure bridges low-level register/pcode probing in `intel_dram.c` with bandwidth-sensitive display subsystems. The enum includes system memory generations and DGFX GDDR variants, so the same model can represent integrated and discrete display-relevant memory.

## Risks
The comment on `ecc_impacting_de_bw` limits its validity to Xe3p_LPD onward. `intel_dram_info()` may return NULL on platforms that do not provide DRAM information, so consumers must avoid assuming universal availability.

## Test/build signals
Build coverage catches enum/type signature changes. Runtime evidence includes populated debug logs from detection and correct behavior when `intel_dram_info()` is NULL on unsupported platforms.
