# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/df_v3_6.h

## Purpose
Declares the DF 3.6 function table, MGCG mode encodings, and an attribute-group extern for consumers that need DF 3.6 sysfs or function-pointer integration.

## Important APIs/Data Structures
- `enum DF_V3_6_MGCG` provides disable and enable-delay values for the DF global clock gater.
- `df_v3_6_attr_groups[]` is declared as an external `struct attribute_group` pointer array.
- `df_v3_6_funcs` is the exported `struct amdgpu_df_funcs` table implemented in `df_v3_6.c`.

## Control Flow
There is no runtime flow in the header. It provides compile-time names used by ASIC setup and the DF implementation.

## Dependencies
- Includes `soc15_common.h`, which supplies SOC15 and AMDGPU declaration context.
- Requires a definition of `struct amdgpu_df_funcs` and `struct attribute_group` in the broader include graph.
- `df_v3_6_funcs` is defined in `df_v3_6.c`.

## Integration Points
- ASIC discovery/setup includes this header to install the DF 3.6 callback table.
- Clock-gating code uses the enum values when writing `DfGlobalClkGater`.
- Any code using `df_v3_6_attr_groups[]` depends on a matching definition being linked.

## Risks
- The header declares `df_v3_6_attr_groups[]`, but the listed implementation creates a `DEVICE_ATTR` directly and does not define that symbol in this file; any consumer expecting it must be backed elsewhere or will hit a link error.
- Changing enum values changes hardware programming.
- Removing SOC15 include context can break consumers that rely on this header transitively.

## Test/Build Signals
- Compile/link success confirms the externs match available object definitions and selected consumers.
- Clock-gating runtime readback should match the enum encoding written by `df_v3_6.c`.
- Link errors around `df_v3_6_attr_groups` are the key signal of declaration/definition drift.
