# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/device/ctrl.c

## Purpose
This file implements the NVIF control object for device-level power-state queries and user power-state policy changes.

## Important APIs/Data Structures
- `struct nvkm_control` stores an NVKM object and associated device pointer.
- `nvkm_control_mthd_pstate_info()` reports clock state count, AC/DC user state, power source, and current pstate.
- `nvkm_control_mthd_pstate_attr()` enumerates clock domains for a requested pstate or current state and reports name/unit/min/max.
- `nvkm_control_mthd_pstate_user()` applies user state through `nvkm_clk_ustate()`.
- `nvkm_control_oclass` exposes `NVIF_CLASS_CONTROL`.

## Control Flow
NVIF method dispatch in `nvkm_control_mthd()` routes method IDs to the pstate info, attr, or user handler. Each handler unpacks versioned arguments, validates clock availability and indices, reads or mutates clock state, and returns NVIF-style errors for unsupported or invalid requests. Object creation allocates `struct nvkm_control`, stores the device, and constructs the object.

## Dependencies
The file depends on `ctrl.h`, core client logging, the clock subdev, NVIF class/method definitions, ioctl tracing, and `nvif_unpack()`.

## Integration Points
`user.c` exposes `nvkm_control_oclass` as a child of the user device object. The clock subdev provides the actual pstate data and policy application.

## Risks
Pstate attribute iteration depends on valid clock domain and pstate lists. The code returns `-ENODEV` when no clock subdev exists, so clients must handle unsupported power management. User pstate requests can affect runtime clocks and should be validated by the clock layer.

## Test/Build Signals
Build validates NVIF structures and clock API usage. Runtime validation includes `NVIF_CONTROL_PSTATE_INFO`, attribute enumeration across all domains, current-state reads, and AC/DC user policy changes.
