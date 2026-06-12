# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn201/dcn201_clk_mgr.h

## Purpose

This header declares the DCN 2.0.1 clock-manager constructor.

## Important APIs/Data Structures

- `dcn201_clk_mgr_construct(struct dc_context *ctx, struct clk_mgr_internal *clk_mgr, struct pp_smu_funcs *pp_smu, struct dccg *dccg)` is the only exported API.
- It does not declare DCN201-specific storage beyond the shared `clk_mgr_internal`.

## Control Flow

There is no runtime control flow in this header. Resource setup includes it and invokes the constructor to install DCN201 callbacks and register tables.

## Dependencies

Callers must have declarations for `struct dc_context`, `struct clk_mgr_internal`, `struct pp_smu_funcs`, and `struct dccg`. The implementation depends on DCN201 register headers and DCN20 shared helpers.

## Integration Points

This header is the compile-time integration point between DCN201 resource construction and `dcn201_clk_mgr.c`.

## Risks

The constructor signature includes `pp_smu`, but the implementation primarily updates local state and shared hardware helpers; callers might assume stronger SMU integration than exists. Passing an incorrect DCCG pointer would break DPP DTO programming.

## Test/Build Signals

Successful compilation and linkage of resource construction code against `dcn201_clk_mgr_construct()` are the build signals. Runtime evidence is DCN201 display initialization using the installed clock callbacks.
