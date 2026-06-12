# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_dpmm/dml2_dpmm_factory.c

## Purpose
`dml2_dpmm_factory.c` creates a DPMM instance and assigns project-specific callbacks for mapping mode results to SoC DPM clocks and watermarks.

## Important APIs/Data Structures
- `dml2_dpmm_create(enum dml2_project_id project_id, struct dml2_dpmm_instance *out)` is the exported factory.
- Dummy callbacks return `true` without changing outputs for unsupported/no-op stages.
- `struct dml2_dpmm_instance` receives `map_mode_to_soc_dpm` and `map_watermarks` callback pointers.

## Control Flow
The factory validates and zeroes `out`, then switches by project. Stage1 gets dummy DPM and watermark callbacks. DCN40 and stage2 get DCN3-style DPM mapping and dummy watermarks. Auto-DRR/SVP gets DCN4 DPM and DCN4 watermarks. DCN42 gets DCN4 DPM and DCN42 watermarks. Invalid/default returns `false`.

## Dependencies
The file includes the DPMM factory header, DCN4 DPMM declarations, and external library dependencies for `memset`.

## Integration Points
Top-level DML2 setup uses this factory after selecting a project. The selected callbacks are invoked after core mode calculations and before final display programming is consumed by the driver.

## Risks
- Dummy callbacks can mask missing feature support if a project is incorrectly mapped.
- New projects require explicit switch entries or they will fail creation.
- Watermark dispatch is project-sensitive; using DCN4 two-set watermarks on DCN42 would lose sets C/D, so the factory mapping is important.

## Test/Build Signals
Tests should verify callback mapping per project ID and invalid-output handling. Functional signals include nonzero clock programming and expected watermark set counts for projects with real callbacks.
