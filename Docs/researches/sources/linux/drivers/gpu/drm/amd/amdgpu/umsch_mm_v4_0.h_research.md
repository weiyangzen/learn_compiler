# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/umsch_mm_v4_0.h

## Purpose
This header declares the VCN 4.0 UMSCH MM function-table installer.

## Important APIs/Data Structures
- `umsch_mm_v4_0_set_funcs(struct amdgpu_umsch_mm *umsch)` installs the static V4.0 `struct umsch_mm_funcs` table into an `amdgpu_umsch_mm` instance.

## Control Flow
There is no executable control flow in the header. The declared function is called by common UMSCH setup when hardware discovery selects the V4.0 backend.

## Dependencies
The declaration requires `struct amdgpu_umsch_mm` to be visible or forward-declared by the including translation unit. The implementation includes the full common UMSCH header.

## Integration Points
`amdgpu_umsch_mm.c` includes this header and calls `umsch_mm_v4_0_set_funcs()` during early init for supported VCN IP versions.

## Risks
- The header does not include `amdgpu_umsch_mm.h`; include order must provide the struct declaration before use.
- Only one installer is declared, so all V4.0 behavior lives behind the implementation's static function table.

## Test/Build Signals
- Build signal: callers must compile with a visible `struct amdgpu_umsch_mm` declaration and link to `umsch_mm_v4_0.c`.
- Runtime signal: after calling the installer, common UMSCH code should find non-null hooks for firmware load, ring start/stop, hardware resources, and queue operations.
