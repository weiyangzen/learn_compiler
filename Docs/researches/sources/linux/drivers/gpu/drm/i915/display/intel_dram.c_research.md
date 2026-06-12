# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dram.c

## Purpose
`intel_dram.c` detects display-relevant memory topology and DRAM type across Intel display generations. The collected `dram_info` feeds bandwidth, watermark, and platform policy decisions elsewhere in the display driver.

## Important APIs/data structures
The exported APIs are `intel_dram_detect()`, `intel_fsb_freq()`, `intel_mem_freq()`, `intel_dram_info()`, and `intel_dram_type_str()`. Internal structures `dram_dimm_info` and `dram_channel_info` describe DIMM size, width, ranks, channel population, 16Gb DIMM presence, and symmetry.

## Control flow
Early generations read clock strap and memory frequency registers through uncore or VLV IOSF sideband helpers. Gen9/Gen11 paths parse MCHBAR channel and DIMM registers, compute channels/ranks/symmetry, and identify 16Gb DIMMs. Broxton/Geminilake parse DUNIT registers. Gen11/Gen12 use pcode global memory information for type, channel count, QGV, and PSF GV points. Display version 14+ reads `MTL_MEM_SS_INFO_GLOBAL`, including DGFX GDDR/GDDR_ECC and Xe3p ECC bandwidth impact. `intel_dram_detect()` allocates managed `dram_info`, chooses the generation-specific path, logs results, and intentionally does not abort probe on detection failure.

## Dependencies
The file depends on DRM managed allocation and logging, pcode register definitions, display core/platform helpers, MCHBAR register definitions, parent pcode access, uncore reads, and VLV IOSF sideband access.

## Integration points
`display->dram.info` is the stable handoff to later display code through `intel_dram_info()`. Frequency helpers are also used for older platform programming where FSB or memory speed affects display limits.

## Risks
Register encodings vary sharply by generation. Several fallback paths use `MISSING_CASE()` and return unknown or zero, so consumers must handle incomplete information. The detection code treats failures as non-fatal, which protects probe but can leave bandwidth policy conservative or under-informed.

## Test/build signals
Compile coverage should validate register masks and pcode constants. Runtime signals include debug logs for DRAM type/channels/QGV/PSF GV, successful probe on platforms with unavailable registers, and display bandwidth tests across Gen9, Gen11/12, Xe_LPD, DGFX, and legacy i9xx/ILK systems.
