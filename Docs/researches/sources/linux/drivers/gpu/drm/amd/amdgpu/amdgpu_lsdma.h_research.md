# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_lsdma.h

## Purpose
`amdgpu_lsdma.h` declares the LSDMA function table and common wrapper APIs. It abstracts low-speed DMA memory copy/fill operations and optional memory power-gating updates behind ASIC-specific callbacks.

## Important APIs/Data Structures
- `struct amdgpu_lsdma` contains the active `amdgpu_lsdma_funcs` pointer.
- `struct amdgpu_lsdma_funcs` provides `copy_mem`, `fill_mem`, and `update_memory_power_gating` callbacks.
- Public APIs are `amdgpu_lsdma_copy_mem()`, `amdgpu_lsdma_fill_mem()`, and `amdgpu_lsdma_wait_for()`.

## Control Flow
The header itself defines no execution, but callers route copy/fill requests through the common wrappers in `amdgpu_lsdma.c`, which then call the function table installed by the hardware-specific implementation.

## Dependencies
The header assumes AMDGPU core types such as `struct amdgpu_device`, fixed-width integer types, and `bool` are available through includers. It is intentionally small and does not include heavyweight dependencies.

## Integration Points
ASIC-specific LSDMA code fills the function table. Generic memory initialization, copy, or fill paths call the wrappers when LSDMA is available. Power management code can call `update_memory_power_gating` through the function table if the backend supplies it.

## Risks
The function table has no built-in capability flags or null-safety; callers must ensure functions are installed before use. The API exposes GPU physical addresses and sizes directly, so alignment and address-range validity are backend responsibilities.

## Test/Build Signals
Build coverage should verify every backend implements the expected callback signatures. Runtime coverage should include absent/disabled LSDMA handling, power-gating callback behavior, and copy/fill correctness across chunk boundaries.
