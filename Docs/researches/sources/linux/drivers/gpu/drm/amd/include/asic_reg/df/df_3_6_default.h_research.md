# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/df/df_3_6_default.h

## Purpose

This header provides default-value metadata for the AMD Data Fabric 3.6 register set represented in this subset. It defines the reset/default value of `FabricConfigAccessControl` as `0x00000000`.

## Important APIs/Data Structures

- `_df_3_6_DEFAULT_HEADER` is the include guard.
- `mmFabricConfigAccessControl_DEFAULT` is the exported default macro.
- There are no structs, functions, or data objects; this is a generated macro-only hardware metadata file.

## Control Flow

There is no runtime control flow. The only conditional behavior is the include guard preventing duplicate macro definitions during compilation.

## Dependencies

The header has no includes. It is intended to be interpreted alongside the DF 3.6 offset and sh/mask headers, where the same register name and bit fields are defined.

## Integration Points

AMDGPU initialization, diagnostics, or generated register tables can use this default when validating the DF 3.6 fabric configuration access register. It is part of the conventional offset/default/sh-mask split used by AMD ASIC register headers.

## Risks

- Only one default value is present, so users must not infer defaults for the broader DF 3.6 register set from this file.
- The macro name is not revision-qualified beyond the header selection, so accidental inclusion order with other DF default headers could be confusing in large generated code paths.
- Hardware default values can vary by ASIC revision or stepping; stale metadata will not be caught by the compiler.

## Test/Build Signals

Basic validation is successful preprocessing in an AMDGPU build that includes DF 3.6 headers. Runtime confidence comes from diagnostics that compare `FabricConfigAccessControl` against `0x00000000` at expected reset or initialization checkpoints.
