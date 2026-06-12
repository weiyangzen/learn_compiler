# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_pmu.h

## Purpose

`amdgpu_pmu.h` defines the public PMU lifecycle API and enum values used to classify AMDGPU perf PMUs and typed event configurations.

## Important APIs/data structures

- `enum amdgpu_pmu_perf_type` distinguishes no PMU, DF-only PMU, and general all-event PMU.
- `enum amdgpu_pmu_event_config_type` identifies event routing types stored in raw perf config, currently none, DF, XGMI, and max.
- `AMDGPU_PMU_EVENT_CONFIG_TYPE_SHIFT` and `AMDGPU_PMU_EVENT_CONFIG_TYPE_MASK` define the 64-bit config field used to encode event config type.
- Public functions are `amdgpu_pmu_init` and `amdgpu_pmu_fini`.

## Control flow

AMDGPU device initialization calls `amdgpu_pmu_init`, which registers ASIC-supported perf PMUs. Device teardown calls `amdgpu_pmu_fini`, which unregisters and frees PMU entries owned by that device. The config type enum is used during perf event add/start/read/stop routing.

## Dependencies

- Depends on `struct amdgpu_device` being declared by including context.
- The implementation depends on Linux perf events and AMDGPU DF counter callbacks.

## Integration points

- Included by AMDGPU PMU implementation and any device lifecycle code that initializes or tears down PMUs.
- The config type constants define the ABI emitted in PMU sysfs event files and interpreted from perf raw configs.

## Risks

- Changing enum values or config bit positions would affect userspace-visible perf event encodings.
- `AMDGPU_PMU_PERF_TYPE_ALL` can hold multiple event config types, so callers must preserve type bits in raw config.

## Test/build signals

- Compile coverage verifies lifecycle prototypes and enum users.
- Runtime coverage comes from PMU sysfs registration and perf events using config bits 56:63.
