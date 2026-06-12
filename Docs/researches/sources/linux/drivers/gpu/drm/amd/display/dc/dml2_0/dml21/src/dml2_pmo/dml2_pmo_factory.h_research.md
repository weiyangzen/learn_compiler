# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_factory.h

## Purpose

This header exposes the PMO factory API for constructing a project-specific `struct dml2_pmo_instance`.

## Important APIs/Data Structures

- `dml2_pmo_create` accepts a DML2 project ID and an output PMO instance.
- `struct dml2_pmo_instance` and `enum dml2_project_id` come from included shared top/internal headers.

## Control Flow

- Callers include this header, allocate or reference storage for a PMO instance, and call `dml2_pmo_create`.
- The implementation initializes the output function pointers and returns true only for supported projects.

## Dependencies

- Includes `dml2_internal_shared_types.h` for the PMO instance definition.
- Includes `dml_top_types.h` for project identifiers and top-level DML2 public types.

## Integration Points

- Used by SOC15 top initialization to create PMO after core/DPMM/MCG components are created.
- Also included by the DCN4 FAMS2 implementation, which uses shared PMO types from the factory header path.

## Risks

- The header is minimal and delegates all support-matrix behavior to the `.c` file; users cannot infer supported project IDs from the declaration alone.
- Any split of PMO instance types or project enums must keep both included headers compatible.

## Test/Build Signals

- Build signal: including this header should be sufficient to call the factory from top initialization code.
- Link signal: one definition of `dml2_pmo_create` must be present in the DML2.1 build.
