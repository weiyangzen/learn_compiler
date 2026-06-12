# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_factory.c

## Purpose
`dml2_core_factory.c` creates a `dml2_core_instance` for a requested DML2 project and assigns the correct core function table. It is the project dispatch point for DCN4-family mode support, programming, informative output, and mcache allocation.

## Important APIs/Data Structures
- `dml2_core_create(enum dml2_project_id project_id, struct dml2_core_instance *out)` is the only exported function in this file.
- `struct dml2_core_instance` is zeroed, tagged with `project_id`, and populated with function pointers such as `initialize`, `mode_support`, `mode_programming`, `populate_informative`, and `calculate_mcache_allocation`.
- DCN40, DCN4 stage2, and auto-DRR/SVP use `core_dcn4_*`; DCN42 uses `core_dcn42_initialize` with the shared DCN4 operational callbacks.

## Control Flow
The function validates `out`, clears the output instance, stores the project ID, then switches on `project_id`. Supported projects assign function pointers and return `true`; stage1 and invalid/default projects return `false` or leave the instance without operational callbacks.

## Dependencies
The file includes `dml2_core_factory.h`, `dml2_core_dcn4.h`, and `dml2_external_lib_deps.h` for the instance definition, DCN4 callbacks, `memset`, and boolean support.

## Integration Points
Top-level DML2 setup calls this factory before invoking core calculations. Its outputs are later used by DML2 orchestration, PMO, DPMM, and register programming paths that expect the instance callbacks to be non-null for supported projects.

## Risks
- A new project ID must be added here or DML2 core creation silently fails for that project.
- Stage1 deliberately returns unsupported; callers must handle a `false` result.
- DCN42 shares most DCN4 callbacks, so incompatible future DCN42 behavior would require additional dispatch entries.

## Test/Build Signals
Unit or integration tests should assert true/false results per `dml2_project_id` and verify callback pointer selection. Compile-time failures would catch missing declarations in `dml2_core_dcn4.h`.
