# Research: sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.h

## Purpose

This header exposes the NBIO v7.9 RAS system-function table used by rascore to control RAS interrupt sources on AMDGPU devices.

## Important APIs/Data Structures

- Declares `extern const struct ras_nbio_sys_func amdgpu_ras_nbio_sys_func_v7_9`.
- Includes `ras.h` for `struct ras_nbio_sys_func`.

## Control Flow

- There is no executable logic in the header.
- Manager configuration selects this backend for compatible NBIO IP versions.

## Dependencies

- Depends on rascore's NBIO system-function contract.
- Requires `amdgpu_ras_nbio_v7_9.o` to provide the exported symbol.

## Integration Points

- Included by `amdgpu_ras_mgr.c` when populating `ras_core_config.nbio_cfg`.
- Indirectly connects rascore hardware initialization to AMDGPU IRQ source setup.

## Risks

- Installing the v7.9 backend for a different NBIO version can register incorrect interrupt IDs.
- Missing object linkage produces unresolved symbol failures.

## Test/Build Signals

- Build signal: the manager resolves `amdgpu_ras_nbio_sys_func_v7_9`.
- Runtime signal: rascore can enable/disable NBIO RAS interrupts through this function table.
