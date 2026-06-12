# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn10/rv2_clk_mgr.h

## Purpose

This header declares the Raven 2 clock-manager constructor.

## Important APIs/Data Structures

- `rv2_clk_mgr_construct(struct dc_context *ctx, struct clk_mgr_internal *clk_mgr, struct pp_smu_funcs *pp_smu)` is the only exported symbol.
- The header defines no RV2-specific storage type.

## Control Flow

There is no runtime control flow in the header. Including code calls the constructor during RV2 resource setup; the implementation delegates to RV1 construction and overrides internal clock setters.

## Dependencies

The declaration expects includers to provide `struct dc_context`, `struct clk_mgr_internal`, and `struct pp_smu_funcs`. The implementation depends on `rv1_clk_mgr.c` and DCE112 clock helpers.

## Integration Points

This file is the compile-time entry point for wiring the RV2 display resource path to the RV2 clock manager.

## Risks

The minimal interface hides the fact that RV2 behavior is largely inherited from RV1. Incorrect resource selection could install RV2 internal setters on hardware that expects VBIOS SMU DISPCLK programming.

## Test/Build Signals

Successful build requires all callers to resolve `rv2_clk_mgr_construct()`. Runtime validation is through RV2 initialization and clock updates during display bring-up and resume.
