# Research: sources/linux/drivers/gpu/drm/msm/adreno/a4xx_catalog.c

## Purpose

This file declares the supported Adreno A4xx catalog entries. It maps A405, A420, and A430 chip IDs to common generation metadata, firmware names, GMEM sizes, and `a4xx_gpu_funcs`.

## Important APIs/Data Structures

- `static const struct adreno_info a4xx_gpus[]` is the static match table.
- Each entry sets `.family = ADRENO_4XX`, `.revn`, PM4/PFP firmware names, `.gmem`, `.inactive_period`, and `.funcs`.
- `DECLARE_ADRENO_GPULIST(a4xx)` publishes the list for the common Adreno catalog lookup.

## Control Flow

The file contains static data only. During probe, common Adreno matching can select one of these entries from the chip ID and pass its metadata to `adreno_gpu_init()` and chip helper predicates used by `a4xx_gpu.c`.

## Dependencies

The catalog depends on `adreno_gpu.h` for `struct adreno_info` and macros, plus `a4xx_gpu.h` for `a4xx_gpu_funcs`.

## Integration Points

The `.revn` values drive predicates such as `adreno_is_a405()`, `adreno_is_a420()`, and `adreno_is_a430()`. Firmware names feed the common firmware request path. GMEM sizing affects OCMEM allocation and register programming in `a4xx_hw_init()`. The `.funcs` pointer connects matched devices to the A4xx backend.

## Risks

All listed A4xx GPUs share A420 PM4/PFP firmware names, so firmware compatibility assumptions are centralized here. A missing or incorrect revision value can route hardware through the wrong VBIF, clock gating, power-collapse, or register-dump path. Because only three chip IDs are listed, new A4xx variants need explicit catalog extension before the driver can initialize them.

## Test/Build Signals

Build success requires the A4xx function table and catalog macros. Runtime signals are correct GPU identification, firmware request success, and expected chip-specific behavior in `a4xx_hw_init()` and `a4xx_pm_resume()/suspend()`. Hardware smoke coverage should include A405 because it uses a different register dump table and lacks CCU programming.
