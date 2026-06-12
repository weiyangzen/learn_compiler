# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_jpeg.h

## Purpose
`amdgpu_jpeg.h` defines the shared JPEG block state, register access macros, caps, limits, RAS wrapper, and public helper APIs. It supports multiple JPEG instances and rings, dynamic power gating SRAM programming, RAS poison handling, reset reporting, state dumps, and command stream parsing.

## Important APIs/Data Structures
- Limits include `AMDGPU_MAX_JPEG_INSTANCES`, `AMDGPU_MAX_JPEG_RINGS`, and register validation ranges.
- DPG macros write/read JPEG SRAM or append indirect SRAM update pairs.
- `struct amdgpu_jpeg_inst` stores decode rings, IRQ sources, external register offsets, DPG SRAM BO state, pause state, and AID ID.
- `struct amdgpu_jpeg` stores instance/ring counts, internal register offsets, harvest mask, idle work, power-gating lock, RAS state, caps, reset mask, and IP dump buffers.
- Public declarations cover init/fini, suspend/resume, ring use, ring/IB tests, RAS, PSP SRAM update, debugfs/sysfs, state dump, and CS parsing.

## Control Flow
The header describes state initialized by ASIC-specific JPEG code and common helpers in `amdgpu_jpeg.c`. Runtime paths use per-instance rings for decode work, call DPG macros during power management programming, and use `amdgpu_jpeg_dec_parse_cs()` before accepting user command buffers.

## Dependencies
It includes `amdgpu_ras.h` and `amdgpu_cs.h`, and expects AMDGPU core types, ring types, BO types, DRM printer, and packet/register macros to be available through the wider driver include graph.

## Integration Points
JPEG IP implementations fill register offsets, ring objects, IRQ sources, RAS object pointers, and capability flags. KMS queries use instance/ring counts. Reset and RAS code use `supported_reset`, `ras_if`, and IRQ sources. Debug and coredump code use `ip_dump`, `reg_list`, and `reg_count`.

## Risks
Several macros refer to an `adev` variable from the surrounding scope, so misuse outside established call sites can be fragile. SOC15 and SOC24 DPG macros differ in behavior and return style. Fixed register ranges must track hardware generations. Multi-instance ring indexing depends on `ring->me` and `ring->pipe` matching the instance/register arrays.

## Test/Build Signals
Build coverage should include ASIC-specific JPEG versions that use the DPG macros. Runtime validation should cover harvested configurations, multiple instances/rings, DPG direct and indirect modes, RAS poison IRQs, sysfs/debugfs exposure, and parser acceptance/rejection for valid and invalid JPEG packets.
