# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn315/dcn315_clk_mgr.h

## Purpose
This header declares the DCN315 clock-manager wrapper type and the construct/destroy entry points needed by display-resource setup.

## Important APIs/Data Structures
- `struct dcn315_smu_watermark_set` stores the SMU-visible watermark pointer and its GPU MC address.
- `struct clk_mgr_dcn315` embeds `struct clk_mgr_internal` and carries the DCN315 watermark set.
- `dcn315_clk_mgr_construct()` initializes a DCN315 clock manager with context, SMU callbacks, and DCCG.
- `dcn315_clk_mgr_destroy()` releases DCN315-owned allocations.

## Control Flow
The header declares object layout and lifecycle functions only. The implementation assigns the `clk_mgr_funcs` table during construction, after which common display code calls the DCN315-specific callbacks through the embedded base object.

## Dependencies
It includes `clk_mgr_internal.h` for the embedded base type, DC context types, `union large_integer`, and clock-manager dependencies. It forward-declares `struct dcn315_watermarks`, whose concrete firmware layout is defined in `dcn315_smu.h`.

## Integration Points
This is the type boundary between ASIC resource creation and DCN315-specific clock policy. The watermark address pair is the bridge from the clock manager to PMFW table transfer, while the embedded base integrates with the generic DC clock-manager callback path.

## Risks
The minimal header exposes only lifecycle functions, so external code should not assume access to DCN315 update helpers directly. The forward-declared watermark type must match the SMU header used by the implementation.

## Test/Build Signals
Compilation validates structure layout and constructor/destructor signatures. Runtime validation is visible through successful construction, watermark allocation/free, and callback dispatch via `clk_mgr_funcs`.
