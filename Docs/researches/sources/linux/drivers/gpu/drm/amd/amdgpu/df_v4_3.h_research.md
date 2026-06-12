# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/df_v4_3.h

## Purpose
Declares the DF 4.3 AMDGPU callback table for hardware-generation selection.

## Important APIs/Data Structures
- `df_v4_3_funcs` is the exported `struct amdgpu_df_funcs` table implemented in `df_v4_3.c`.
- Includes `soc15_common.h` for SOC15/AMDGPU declaration context.
- Header guard `__DF_V4_3_H__` prevents repeated declarations.

## Control Flow
No executable flow exists in the header. It enables compile-time references to the DF 4.3 function table.

## Dependencies
- Depends on SOC15 common declarations and the broader AMDGPU include graph for `struct amdgpu_df_funcs`.
- Requires `df_v4_3.o` to provide the extern symbol.

## Integration Points
- ASIC discovery/setup includes this header when choosing the DF callback table.
- RAS behavior reaches this generation through the exported table's `.query_ras_poison_mode` slot.

## Risks
- Header and implementation symbol drift will produce link failures.
- Because only the function table is declared, consumers cannot infer which callbacks are populated without checking `df_v4_3.c`.

## Test/Build Signals
- Compile/link success validates the declaration and object linkage.
- Runtime RAS query behavior confirms the selected table is installed on DF 4.3 hardware.
