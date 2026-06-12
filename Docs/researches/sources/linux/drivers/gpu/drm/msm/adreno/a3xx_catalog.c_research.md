# Research: sources/linux/drivers/gpu/drm/msm/adreno/a3xx_catalog.c

## Purpose

This file declares the supported Adreno A3xx GPU catalog entries. It maps hardware chip IDs to firmware names, revision numbers, GMEM sizes, inactive periods, family classification, and the A3xx function table.

## Important APIs/Data Structures

- `static const struct adreno_info a3xx_gpus[]` is the authoritative A3xx match table for this subset.
- `ADRENO_CHIP_IDS(...)` groups one or more encoded chip IDs for a single logical GPU entry.
- Each entry sets `.family = ADRENO_3XX`, `.fw[ADRENO_FW_PM4]`, `.fw[ADRENO_FW_PFP]`, `.gmem`, `.inactive_period`, and `.funcs = &a3xx_gpu_funcs`.
- `DECLARE_ADRENO_GPULIST(a3xx)` publishes the table to the shared Adreno catalog mechanism.

## Control Flow

There is no runtime algorithm beyond static registration. During platform/device matching, the shared Adreno code can search this declared list, find a matching chip ID, and use the selected `adreno_info` to request firmware, size GMEM behavior, report revision, and call A3xx generation callbacks.

## Dependencies

The file depends on `adreno_gpu.h` for `struct adreno_info`, firmware slot indices, chip ID macros, and the list declaration macro. It depends on `a3xx_gpu.h` for `a3xx_gpu_funcs`.

## Integration Points

The catalog entries drive `a3xx_gpu_init()` and the common `adreno_gpu_init()` path by providing the selected function table and firmware names. Revision values influence chip helper predicates such as `adreno_is_a305()`, `adreno_is_a320()`, and `adreno_is_a330()` used in `a3xx_gpu.c`. GMEM sizes are consumed by render setup and debug information in shared Adreno code.

## Risks

Incorrect chip IDs, firmware names, or `revn` values can route a GPU to the wrong register programming path. Several entries share `a300_pm4.fw`/`a300_pfp.fw` or `a330_pm4.fw`/`a330_pfp.fw`; firmware compatibility is therefore catalog-critical. The comments around A305C/A307-style revision numbering show that logical revision does not always map directly to chip ID encoding.

## Test/Build Signals

Build success validates that `a3xx_gpu_funcs` and the catalog macros are visible. Runtime signals include correct GPU identification logs, successful PM4/PFP firmware request, and generation predicates selecting the expected VBIF/clock path in `a3xx_hw_init()`. Hardware coverage should include at least one A305/A306-class and one A320/A330-class entry because their setup paths differ.
