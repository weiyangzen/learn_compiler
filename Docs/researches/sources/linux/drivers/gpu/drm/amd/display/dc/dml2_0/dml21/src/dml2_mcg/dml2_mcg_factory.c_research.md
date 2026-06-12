# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_mcg/dml2_mcg_factory.c

## Purpose
`dml2_mcg_factory.c` creates an MCG instance and selects the project-specific minimum clock table builder.

## Important APIs/Data Structures
- `dml2_mcg_create(enum dml2_project_id project_id, struct dml2_mcg_instance *out)` is the exported factory.
- `struct dml2_mcg_instance` receives a `build_min_clock_table` callback.
- A dummy builder returns `true` for stage1.

## Control Flow
The factory validates and zeroes `out`, switches on the project ID, and assigns a builder. Stage1 gets a dummy builder; DCN40, DCN4 stage2, and auto-DRR/SVP get `mcg_dcn4_build_min_clock_table`; DCN42 gets `mcg_dcn42_build_min_clock_table`; invalid/default returns `false`.

## Dependencies
Includes the MCG factory header, DCN4 and DCN42 MCG headers, and external library dependencies for `memset`.

## Integration Points
Top-level DML2 setup uses the created MCG instance before DPMM needs minimum clock tables. DPMM latency and bandwidth-to-clock mapping depends on this factory selecting the correct table builder.

## Risks
- Dummy stage1 behavior can hide missing min-clock data if stage1 later needs real DPM constraints.
- New project IDs must be explicitly mapped.
- DCN42 uses a different table model; mapping it to DCN4 would calculate incorrect DRAM bandwidth and UCLK data.

## Test/Build Signals
Tests should assert callback selection for each project and false returns for invalid/null cases. Runtime signals include populated `dml2_mcg_min_clock_table` entries consumed successfully by DPMM.
