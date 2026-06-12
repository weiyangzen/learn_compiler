# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v6_0.c

## Purpose
`umc_v6_0.c` provides a minimal UMC 6.0 function table. Its only behavior is register initialization across a fixed 4-by-4 instance/channel grid.

## Important APIs/Data Structures
- `umc_v6_0_init_registers()` writes `0x1002` to each computed UMC register address.
- `umc_v6_0_funcs` exports the `.init_registers` callback as a `struct amdgpu_umc_funcs`.

## Control Flow
Initialization runs nested loops over four UMC instances and four channels. For each pair, it computes `(i * 0x100000 + 0x5010c + j * 0x2000) / 4` and writes `0x1002` through `WREG32`.

## Dependencies
The file depends on `umc_v6_0.h` and `amdgpu.h` for the UMC function-table type and MMIO register write helper. It does not use the generic RAS flow.

## Integration Points
Device setup code can install `umc_v6_0_funcs` for hardware that needs this legacy register programming during UMC initialization.

## Risks
- The address arithmetic is fully hard-coded and assumes a fixed 4x4 topology.
- There is no readback or error handling; incorrect MMIO offsets would silently program the wrong registers.
- The meaning of `0x1002` is not documented in the file, making future changes dependent on external hardware knowledge.

## Test/Build Signals
- Build signal: `struct amdgpu_umc_funcs` must expose `.init_registers`.
- Runtime signal: supported UMC 6.0 devices should complete initialization without MMIO faults and show expected register values after programming.
