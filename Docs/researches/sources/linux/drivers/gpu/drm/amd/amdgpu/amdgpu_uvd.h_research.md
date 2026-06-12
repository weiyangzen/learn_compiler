# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_uvd.h

## Purpose
`amdgpu_uvd.h` declares the data model and public API for the legacy AMDGPU UVD video decode block and its encode rings on older ASICs.

## Important APIs/Data Structures
- Constants define default and maximum handle counts, stack/heap/session sizes, firmware offset, and maximum UVD instances.
- `AMDGPU_UVD_FIRMWARE_SIZE(adev)` computes aligned firmware size from the common firmware header.
- `struct amdgpu_uvd_inst` holds per-instance VCPU BO state, CPU/GPU addresses, saved suspend image, decode ring, encode rings, IRQ source, and soft reset register state.
- `struct amdgpu_uvd` holds firmware/version state, handle ownership arrays, scheduler entity, idle work, harvest config, decode width tracking, key selection, and shared IB BO.
- Public functions cover software init/fini, entity init, suspend/resume, create/destroy messages, handle cleanup, CS parsing, power-use bracketing, IB testing, and used-handle counting.

## Control Flow
The header supports an initialization path that loads firmware and allocates VCPU memory, a command path that parses UVD IBs and manages handles, a cleanup path that sends destroy messages for file-owned sessions, and idle/power paths that bracket ring usage.

## Dependencies
It relies on AMDGPU core types such as `amdgpu_bo`, `amdgpu_ring`, `amdgpu_irq_src`, `amdgpu_device`, `amdgpu_cs_parser`, `amdgpu_job`, `amdgpu_ib`, DRM file references, scheduler entities, delayed work, firmware headers, and atomics.

## Integration Points
The structures are embedded in `struct amdgpu_device` as `adev->uvd`. The API is consumed by ASIC-specific UVD IP block code, command submission, file close cleanup, power management, and reset/suspend/resume flows.

## Risks
The fixed handle arrays require careful atomic ownership updates. Harvest configuration must be respected for multi-instance devices. Firmware-size and BO-size calculations depend on valid firmware headers. Legacy UVD address-width differences are represented here and must match implementation assumptions.

## Test/Build Signals
Compilation of UVD implementation and ASIC IP files validates declarations. Runtime signals include firmware load logs, ring tests, handle counts, successful suspend/resume, correct idle power work behavior, and parse rejection of malformed UVD IBs.
