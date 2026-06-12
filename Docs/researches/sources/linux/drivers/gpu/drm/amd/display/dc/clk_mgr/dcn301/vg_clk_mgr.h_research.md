# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn301/vg_clk_mgr.h

## Purpose

This header defines the Van Gogh clock-manager wrapper structure and constructor/destructor interface.

## Important APIs/Data Structures

- `struct smu_watermark_set` stores a `struct watermarks *` plus its GPU memory address.
- `struct clk_mgr_vgh` embeds `struct clk_mgr_internal` and adds the SMU watermark set.
- `vg_clk_mgr_construct()` and `vg_clk_mgr_destroy()` manage the Van Gogh clock manager lifecycle.
- External `ddr4_wm_table` and `lpddr5_wm_table` declarations provide memory-type-specific watermark defaults.

## Control Flow

The header has no runtime control flow. It defines the object layout used by construction and destruction in `vg_clk_mgr.c`.

## Dependencies

The header includes `clk_mgr_internal.h` and forward declares `struct watermarks`. The watermark struct itself is defined in `dcn301_smu.h`.

## Integration Points

Resource setup allocates `struct clk_mgr_vgh` and calls the constructor. Runtime watermark notification accesses `smu_wm_set` through `container_of()` using this layout.

## Risks

The embedded layout is required for `TO_CLK_MGR_VGH()` casts in the implementation; changing field order would break those casts. External watermark table definitions must be linked. The header separates `struct watermarks` definition from the pointer field, so consumers needing table contents must include `dcn301_smu.h`.

## Test/Build Signals

Build signals are successful construction/destruction calls and resolution of external watermark tables. Runtime evidence is correct allocation/free of the SMU watermark buffer and successful watermark notification.
