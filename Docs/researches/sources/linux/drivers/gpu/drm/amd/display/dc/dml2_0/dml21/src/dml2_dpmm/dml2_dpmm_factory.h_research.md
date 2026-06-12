# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_dpmm/dml2_dpmm_factory.h

## Purpose
`dml2_dpmm_factory.h` declares the DPMM factory interface for creating project-specific display power management mapper instances.

## Important APIs/Data Structures
- Declares `dml2_dpmm_create(enum dml2_project_id project_id, struct dml2_dpmm_instance *out)`.
- Uses `struct dml2_dpmm_instance` and `enum dml2_project_id` from included DML2 shared/top-level type headers.

## Control Flow
No runtime control flow is present. The implementation in `dml2_dpmm_factory.c` performs project dispatch.

## Dependencies
It includes `dml2_internal_shared_types.h` and `dml_top_types.h`.

## Integration Points
Included by DML2 initialization code that needs to wire DPMM callbacks for the selected project.

## Risks
- The header does not communicate dummy versus real callback behavior; callers must check the factory result and project mapping.
- Signature changes affect all DPMM creation call sites.

## Test/Build Signals
Successful compile and link against `dml2_dpmm_create` are the primary build signals. Runtime checks should cover all supported project IDs and null output handling.
