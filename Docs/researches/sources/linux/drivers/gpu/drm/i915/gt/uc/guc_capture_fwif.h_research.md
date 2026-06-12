# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/guc_capture_fwif.h

## Purpose
This header defines firmware-interface structures for GuC error-state capture, including ADS registration lists, captured output records, and driver-side capture bookkeeping.

## Important APIs/Data Structures
Key types include `__guc_capture_bufstate`, `__guc_capture_parsed_output`, `guc_debug_capture_list`, `__guc_mmio_reg_descr(_group)`, `guc_state_capture_t`, `guc_state_capture_group_t`, `__guc_capture_ads_cache`, and `intel_guc_state_capture`.

## Control Flow
The header has no executable flow. Capture setup code registers lists with GuC through ADS, GuC writes capture groups into log buffers before reset, and parser code moves decoded nodes from a preallocated cache list to an output list.

## Dependencies
It includes Linux types and `intel_guc_fwif.h` for GuC capture constants, MMIO register structures, engine class limits, and capture-list type identifiers.

## Integration Points
`intel_guc_ads.c` asks capture code for ADS-ready lists and null headers. GuC error notification and i915 GPU coredump paths consume parsed `intel_guc_state_capture` output.

## Risks
The data layout is firmware-facing and packed. Capture processing cannot allocate freely during reset/CT handling, so preallocation sizes and list management are important. Incorrect register lists or masks can produce incomplete or misleading error dumps.

## Test/Build Signals
Build signal is successful use by capture and ADS code. Runtime signals include valid ADS capture-list registration, parsed full or partial capture groups, and useful register dumps in GPU coredumps.
