# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v6_0.h

## Purpose
This header declares the UMC 6.0 function table used by AMDGPU memory-controller initialization.

## Important APIs/Data Structures
- `umc_v6_0_funcs` is declared as an external `const struct amdgpu_umc_funcs`.
- The include guard isolates the declarations for UMC 6.0 users.

## Control Flow
There is no executable control flow. The header only exposes the implementation's callback table.

## Dependencies
It includes `soc15_common.h` and `amdgpu.h` for SOC15 and AMDGPU type definitions.

## Integration Points
GMC or ASIC setup code can include this header and assign `umc_v6_0_funcs` to the device's UMC function pointer table.

## Risks
- The header exposes only the function table, so all behavior depends on the corresponding C file remaining linked.
- Consumers must select it only for hardware matching the hard-coded UMC 6.0 register layout.

## Test/Build Signals
- Build signal: linking should resolve `umc_v6_0_funcs` when UMC 6.0 support is enabled.
- Runtime signal: selecting this table should call the expected init-register routine during UMC setup.
