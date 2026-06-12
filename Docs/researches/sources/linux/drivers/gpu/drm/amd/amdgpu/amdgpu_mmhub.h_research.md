# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_mmhub.h

## Purpose
`amdgpu_mmhub.h` defines MMHUB-facing RAS, function-table, client-name, and helper contracts. It abstracts memory hub operations such as frame-buffer location, GART setup, VM page-table register programming, fault defaults, clock/power gating, and XGMI information.

## Important APIs/Data Structures
- `enum amdgpu_mmhub_ras_memory_id` names MMHUB memory blocks used for RAS reporting.
- `struct amdgpu_mmhub_ras` wraps an `amdgpu_ras_block_object`.
- `struct amdgpu_mmhub_funcs` provides callbacks for FB offsets, init, GART enable/disable, fault policy, clockgating, VM PT registers, power gating, and XGMI info.
- `struct amdgpu_mmhub_client_ids` stores read/write client name tables.
- `struct amdgpu_mmhub` stores RAS state, function table, and client ID metadata.
- Inline helpers initialize client-name info and look up client names.

## Control Flow
The header defines contracts used by generation-specific MMHUB code. Common code calls into `amdgpu_mmhub_funcs` after the ASIC implementation installs the function table. Client-name helpers are pure accessors around the configured table and size.

## Dependencies
It assumes AMDGPU core types, RAS types, and clockgating enums are available via includers. The C file includes RAS headers for registration.

## Integration Points
MMHUB participates in GPU memory management, GART enablement, VM context programming, page fault decoding, clock/power gating, XGMI topology, and RAS reporting. Fault handlers can use `amdgpu_mmhub_client_name()` to turn client IDs into readable names.

## Risks
Client-name lookup returns `NULL` for out-of-range IDs; callers must handle that. Function pointers are optional by type but often required by call sites. The memory ID enum has gaps and hardware-specific meanings, so RAS decoders must stay synchronized with hardware documentation.

## Test/Build Signals
Builds should cover each ASIC MMHUB backend callback table. Runtime validation should cover GART setup/teardown, fault-client name decoding, clockgating state reporting, RAS registration, and XGMI info retrieval on supported devices.
