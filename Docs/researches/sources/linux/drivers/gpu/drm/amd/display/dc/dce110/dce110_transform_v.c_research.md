# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce110/dce110_transform_v.c

## Purpose
This file implements the DCE11 underlay/video transform block. It programs viewport, overscan, scaler taps, ratios, coefficient RAM, line-buffer memory, pixel storage depth, and exposes underlay CSC/regamma callbacks through the transform vtable.

## Important APIs and Data Structures
- Exports `dce110_transform_v_construct()`.
- Defines `struct sclv_ratios_inits` for luma/chroma scale ratios and filter initial values.
- Installs `dce110_xfmv_funcs`, a `struct transform_funcs` table.
- Uses `struct scaler_data`, `struct rect`, `struct dce_transform`, fixed-point ratios, tap counts, and filter coefficient pointers.
- Uses line-buffer constants from the header: 1712 entries and 144 bits per entry.

## Control Flow
`dce110_xfmv_set_scaler()` powers the line buffer, calculates luma/chroma viewports, programs overscan, writes tap configuration, and determines whether scaling is required. When scaling is needed it calculates luma/chroma fixed-point ratios, programs ratio/init registers, fetches 64-phase filter coefficients for each tap count, updates coefficient RAM if pointers changed, then programs viewport registers and signals coefficient update completion.

`program_multi_taps_filter()` disables coefficient memory power gating, waits for memory availability, iterates half-plus-one phases and tap pairs, writes coefficient RAM select/data registers, then restores prior power state. Pixel storage depth maps line-buffer depths to hardware pixel depth and expansion mode. Gamut remap is a no-op; reset clears cached filter pointers.

## Dependencies
- Register headers `dce/dce_11_0_d.h` and `dce/dce_11_0_sh_mask.h`.
- Shared transform definitions from `dce/dce_transform.h`.
- Filter providers `get_filter_2tap_64p()` and `get_filter_4tap_64p()` from the broader transform/scaler code.
- OPP underlay CSC and regamma functions declared by `dce110_transform_v.h`.

## Integration Points
- Constructed for the underlay transform pipe and used by plane scaling and color-management programming.
- Tightly coupled to `dce110_opp_csc_v.c` and `dce110_opp_regamma_v.c` through vtable entries.
- Coordinates with memory input viewport/format decisions and timing generator active dimensions.

## Risks
- The visible source contains duplicated `else` and `set_reg_field_value` fragments, which are build hazards if compiled as shown.
- 420 viewport logic and chroma tap mirroring are format-sensitive; incorrect `scaler_data` can misalign luma/chroma.
- Filter caching compares coefficient pointers, not contents, so provider behavior must be stable.
- `dce110_xfmv_set_pixel_storage_depth()` logs unsupported depths after writing registers.

## Test and Build Signals
- Build signal is successful compilation with the transform and filter helper symbols linked.
- Runtime validation includes no-scale bypass, RGB scaling, 420 luma/chroma scaling, tap changes, coefficient update toggling, line-buffer depth changes, CSC, and regamma.
- No tests were run for this research pass.
