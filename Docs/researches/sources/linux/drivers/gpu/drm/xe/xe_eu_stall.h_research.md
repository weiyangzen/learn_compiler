# Research: sources/linux/drivers/gpu/drm/xe/xe_eu_stall.h

## Purpose
`xe_eu_stall.h` exposes EU stall observation helpers and the platform support predicate.

## Important APIs/data structures
The APIs are `xe_eu_stall_get_per_xecore_buf_size()`, `xe_eu_stall_data_record_size()`, `xe_eu_stall_get_sampling_rates()`, `xe_eu_stall_init()`, and `xe_eu_stall_stream_open()`. The inline `xe_eu_stall_supported_on_platform()` returns true for non-SR-IOV-VF PVC or graphics version 20+ devices.

## Control flow
The header has only the platform predicate. Initialization and observation-open callers use the predicate to skip unsupported devices before allocating stream state or exposing sampling.

## Dependencies
It includes GT types and SR-IOV helpers because support depends on `struct xe_device` fields and `IS_SRIOV_VF()`.

## Integration points
GT setup uses `xe_eu_stall_init()`. Observation UAPI dispatch uses `xe_eu_stall_stream_open()`. Query paths can use the size/rate helpers to describe stream data format.

## Risks
The support predicate is policy-critical: enabling VFs or older platforms would require register and data-format validation. Callers must still handle `xe_eu_stall_init()` returning zero without allocating `gt->eu_stall` on unsupported devices.

## Test/build signals
Build coverage confirms GT/device type visibility. Runtime coverage is platform-gated observation availability and correct record-size/rate reporting.
