# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_factory.c

## Purpose

This file creates project-specific PMO instances by assigning the correct function pointer table into `struct dml2_pmo_instance`. It is the switchboard between legacy DCN3 PMO behavior and DCN4 FAMS2 behavior.

## Important APIs/Data Structures

- `dml2_pmo_create(enum dml2_project_id project_id, struct dml2_pmo_instance *out)` is the single exported factory function.
- `struct dml2_pmo_instance` is cleared and populated with PMO callbacks for initialization, DCC MCache optimization, Vmin, UCLK p-state, and stutter phases.
- Local dummy stutter hooks return false/true/false for init/test/optimize where DCN3 projects need a benign stutter interface but no real optimization.

## Control Flow

- The factory rejects a null output pointer, zeroes the output instance, and switches on `project_id`.
- `dml2_project_dcn4x_stage1` gets FAMS2 initialization and MCache optimization only.
- `dml2_project_dcn40` and `dml2_project_dcn4x_stage2` get DCN3 PMO functions and dummy stutter hooks.
- `dml2_project_dcn42` and `dml2_project_dcn4x_stage2_auto_drr_svp` get full DCN4 FAMS2 PMO phase coverage.
- Invalid or unknown projects leave `result` false.

## Dependencies

- Includes `dml2_pmo_factory.h`, DCN3 and DCN4 PMO headers, and `dml2_external_lib_deps.h` for `memset`.
- Depends on `enum dml2_project_id` and `struct dml2_pmo_instance` from the DML2 shared type headers.

## Integration Points

- `dml2_top_soc15_initialize_instance` calls this factory after MCG, DPMM, and core creation.
- The selected callbacks are later used by the SOC15 top optimization phases without switching on project again.
- This file controls which project IDs can use FAMS2 auto-DRR/SVP behavior.

## Risks

- Missing callback assignments can cause top-level phase calls through null function pointers if a project is routed to an incomplete PMO configuration.
- Dummy stutter functions intentionally report no optimization but a passing test; this is safe only for projects that should ignore the stutter phase.
- Adding a new project ID requires updating this switch or initialization will fail even if other component factories support the project.

## Test/Build Signals

- Build signal: all referenced DCN3 and DCN4 PMO symbols must resolve.
- Factory tests should verify null output rejection, zeroed output initialization, and expected callback assignment for each supported project ID.
- Integration signal: `dml2_top_soc15_initialize_instance` succeeds only when this factory returns true and the selected `initialize` callback succeeds.
