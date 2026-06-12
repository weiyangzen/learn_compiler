# Research: sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_mp1_v13_0.h

## Purpose

This header exposes the MP1 v13.0 RAS system-function table used by rascore configuration. It lets the AMDGPU RAS manager bind rascore MP1 operations to SMU/PMFW-backed implementations.

## Important APIs/Data Structures

- Declares `extern const struct ras_mp1_sys_func amdgpu_ras_mp1_sys_func_v13_0`.
- Includes `ras.h` for the `struct ras_mp1_sys_func` definition.

## Control Flow

- There is no local runtime logic.
- Manager configuration selects this function table for supported MP1 13.0.x IP versions.

## Dependencies

- Depends on rascore's MP1 system-function contract.
- Requires `amdgpu_ras_mp1_v13_0.o` to be linked wherever the symbol is referenced.

## Integration Points

- Included by `amdgpu_ras_mgr.c` during rascore configuration.
- Provides the handoff point from generic rascore MP1 calls to AMDGPU SMU message operations.

## Risks

- If the manager installs this table on an unsupported firmware/IP version, rascore may issue incompatible MP1 messages.
- A stale declaration/object-list mismatch will appear as link errors.

## Test/Build Signals

- Build signal: `amdgpu_ras_mgr.c` resolves `amdgpu_ras_mp1_sys_func_v13_0`.
- Runtime signal: rascore MP1 operations complete on the IP versions that select this table.
