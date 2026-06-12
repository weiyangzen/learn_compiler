# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_top/dml2_top_legacy.h

## Purpose

This header declares the legacy top initialization entry point for DML2.1.

## Important APIs/Data Structures

- `dml2_top_legacy_initialize_instance(struct dml2_initialize_instance_in_out *in_out)` is declared as returning `bool`.
- The parameter type comes from `dml2_internal_shared_types.h`.

## Control Flow

- The header itself has no control flow.
- A caller would pass the top-level initialization parameter block to a legacy initialization implementation.

## Dependencies

- Includes `dml2_internal_shared_types.h` for initialization parameter and instance definitions.

## Integration Points

- Intended to pair with `dml2_top_legacy.c`.
- Not selected by the current `dml2_initialize_instance` switch in the listed top interface file.

## Risks

- The listed `.c` file does not define the declared function, so enabling this path without an implementation causes a linker failure.
- The header gives no project support matrix or initialization semantics.

## Test/Build Signals

- Build signal: code can include the header and compile against the declaration.
- Link signal: only projects with a real legacy implementation should route to this symbol.
