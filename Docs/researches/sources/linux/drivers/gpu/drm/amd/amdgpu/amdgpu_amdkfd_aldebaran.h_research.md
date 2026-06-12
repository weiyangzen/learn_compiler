# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.h

## Purpose

This small header declares the Aldebaran-specific debug helper functions that are shared with other KFD-to-KGD implementations. It exposes only the debug trap enable path and wave launch mode setter.

## Important APIs/Data Structures

- `kgd_aldebaran_enable_debug_trap(struct amdgpu_device *adev, bool restore_dbg_registers, uint32_t vmid)` enables debug trap behavior for a VMID, optionally restoring previous debug registers.
- `kgd_aldebaran_set_wave_launch_mode(struct amdgpu_device *adev, uint8_t wave_launch_mode, uint32_t vmid)` updates the wave launch mode for a target VMID.
- No structures are defined here; the header relies on `struct amdgpu_device` being visible to includers.

## Control Flow

- There is no executable control flow in this header.
- The declarations allow other generation-specific callback tables, notably GC 9.4.3 style code, to reuse Aldebaran debug behavior without including the full C implementation directly.

## Dependencies

- Depends on AMDGPU device type declarations supplied by includers.
- Depends on standard integer and boolean types being available in the includer context.
- Semantically tied to `amdgpu_amdkfd_aldebaran.c`, where both functions are implemented.

## Integration Points

- Included by files that need Aldebaran debug trap and wave launch helpers in their `kfd2kgd_calls` tables.
- Provides a narrow cross-file interface so debug support can be shared while queue and SDMA code remain generation-specific.

## Risks

- The header has no include guard in the visible source, so repeated inclusion relies on current include patterns not causing conflicts.
- Prototype drift between this header and the implementation would fail compilation for users that include it.
- Because it exposes only two functions, callers needing related disable or trap override behavior must still use their own generation-specific implementations.

## Test/Build Signals

- Build signal: any file including this header and assigning these functions into a callback table will catch signature mismatches.
- Runtime signal: debugger trap enable and wave launch mode paths on Aldebaran-derived reuse paths confirm the declarations map to usable implementations.
