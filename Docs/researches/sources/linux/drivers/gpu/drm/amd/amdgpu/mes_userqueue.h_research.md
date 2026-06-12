# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mes_userqueue.h

## Purpose
This header exposes the MES-backed userqueue operation table.

## Important APIs/data structures
The external symbol is `userq_mes_funcs`, a `const struct amdgpu_userq_funcs` implemented in `mes_userqueue.c`. It includes `amdgpu_userq.h` so the function-table type is visible.

## Control flow
There is no executable logic. The header is a declaration layer for wiring MES userqueue support into the wider AMDGPU userqueue manager.

## Dependencies
It depends on `amdgpu_userq.h` for `struct amdgpu_userq_funcs` and related userqueue declarations.

## Integration points
AMDGPU userqueue initialization code can include this header and install `userq_mes_funcs` when queues should be managed by MES firmware.

## Risks
The header exposes a single global function table with no capability flags. Callers must select it only when MES firmware and queue-type support are available.

## Test/build signals
Compilation of users referencing `userq_mes_funcs` is the direct build signal. Runtime validation is performed by the implementation's create/map/unmap/preempt/restore paths.
