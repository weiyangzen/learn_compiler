# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_factory.h

## Purpose
`dml2_core_factory.h` declares the DML2 core factory API used to create architecture-specific core instances.

## Important APIs/Data Structures
- Declares `dml2_core_create(enum dml2_project_id project_id, struct dml2_core_instance *out)`.
- References `struct dml2_core_instance` and `enum dml2_project_id` through included shared/top-level type headers.

## Control Flow
No runtime control flow is implemented in this header. It exposes the creation function implemented in `dml2_core_factory.c`.

## Dependencies
It includes `dml2_internal_shared_types.h` for instance structures and `dml_top_types.h` for project IDs and top-level DML2 enums.

## Integration Points
Used by top-level DML2 initialization code and by any component needing to obtain the core calculation function table before mode support or programming.

## Risks
- Consumers rely on this header for the factory contract; changing the signature requires synchronized updates across DML2 setup code.
- The header does not document which project IDs are supported; callers must inspect the implementation or handle a `false` result.

## Test/Build Signals
Build signals are successful inclusion and linking against `dml2_core_create`. Behavioral validation is performed through factory tests covering supported and unsupported project IDs.
