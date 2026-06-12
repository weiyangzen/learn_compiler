# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn31/dcn31_clk_mgr.h

## Purpose

This header defines the DCN31 clock-manager wrapper structure and public lifecycle/update helpers.

## Important APIs/Data Structures

- `struct dcn31_smu_watermark_set` stores a `struct dcn31_watermarks *` and GPU memory address.
- `struct clk_mgr_dcn31` embeds `struct clk_mgr_internal` and adds the SMU watermark set.
- Public functions include clock equality, initialization, update, construction, DTB reference query, and destruction.

## Control Flow

The header has no executable flow. It defines the object layout consumed by `dcn31_clk_mgr.c`, including the layout needed for `container_of()` casts from `clk_mgr_internal`.

## Dependencies

It includes `clk_mgr_internal.h` and forward declares `struct dcn31_watermarks`, which is defined in `dcn31_smu.h`.

## Integration Points

DCN31 resource construction uses this header to allocate and construct the clock manager. The public helpers can be reused by related variants that share DCN31 clock-state comparison or update behavior.

## Risks

The embedded base object must remain the first field expected by implementation casts. The watermark pointer type is opaque here, so code that fills the table must include the SMU header. Constructor/destructor APIs do not return allocation status, so callers infer success from later behavior.

## Test/Build Signals

Build signals include successful compilation of DCN31 resource setup and implementation with this layout. Runtime validation is correct construction, watermark allocation/free, and clock callback operation.
