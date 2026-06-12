# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce110/dce110_mem_input_v.c

## Purpose
This file implements the DCE11 underlay/video memory-input programming callbacks. It drives the `UNP_*` underlay registers for surface address flips, tiling, plane size, rotation, video pixel format, DVMM PTE settings, display watermarks, and basic allocation/free hooks.

## Important APIs and Data Structures
- Exports `dce110_mem_input_v_construct()`, which installs `dce110_mem_input_v_funcs` on a `struct dce_mem_input`.
- Implements `struct mem_input_funcs` callbacks: surface flip/address programming, PTE VM programming, surface configuration, display/chroma watermarks, allocation, free, and flip-pending query.
- Consumes `struct dc_plane_address`, `struct dc_tiling_info`, `struct plane_size`, `enum surface_pixel_format`, `enum dc_rotation_angle`, and `struct dce_watermarks`.
- Uses DVMM lookup tables `dvmm_Hw_Setting_2DTiling`, `dvmm_Hw_Setting_1DTiling`, and `dvmm_Hw_Setting_Linear` to derive page width/height and minimum PTE-before-flip values.

## Control Flow
Surface flips go through `dce_mem_input_v_program_surface_flip_and_addr()`: it programs update-pending behavior via `set_flip_control()`, writes luma/chroma or graphics primary addresses via `program_addr()`, and stores the requested address. `dce_mem_input_v_is_surface_pending()` reads `UNP_GRPH_UPDATE`; when pending clears it copies `request_address` to `current_address`.

Surface configuration starts in `dce_mem_input_v_program_surface_config()`, enabling the underlay pipe, programming tiling, applying size/rotation, and selecting pixel/video format. VM setup is separate in `dce_mem_input_v_program_pte_vm()`, which chooses luma/chroma PTE table entries from tiling and format, converts table dimensions to log2 page dimensions, chooses rotation-dependent minimum PTEs before flip, and writes `UNP_DVMM_*` and outstanding request limit registers.

Watermark programming is split into shared helpers for urgency, stutter, and NB p-state marks. Luma wrappers target `DPGV0_*` registers; chroma wrappers target `DPGV1_*`. Allocation programs DPGV pixel duration and arbitration defaults when a nonzero pixel clock is supplied.

## Dependencies
- Register definitions: `dce/dce_11_0_d.h`, `dce/dce_11_0_sh_mask.h`, and GMC 8.2 headers.
- Display manager helpers: `dm_read_reg()`, `dm_write_reg()`, `set_reg_field_value()`, `get_reg_field_value()`, `swap()`, `BREAK_TO_DEBUGGER()`.
- Shared DC structures from `mem_input.h`, `dce/dce_mem_input.h`, `dc_types`, and `inc/dce_calcs.h`.

## Integration Points
- Constructed by DCE11 underlay resource code to provide `mem_input` operations for video/underlay planes.
- Couples to transform/timing state through plane size, rotation, total destination line time, and watermarks computed elsewhere.
- Shares the underlay luma/chroma split with DCE110 transform and OPP underlay CSC/regamma code.

## Risks
- The visible source contains duplicated fragments in `program_addr()`, `program_size_and_rotation()`, and `get_dvmm_hw_setting()` that would be syntax or logic hazards unless sanitized by the actual build source.
- `set_flip_control()` ignores `flip_immediate`, so callers may think immediate flips are honored when the hardware path always uses pending-update mode.
- DVMM table defaults fall back to 2D tiling and simple bpp selection; unsupported formats or tiling modes may silently get approximate settings.
- Hard-coded request limits and arbitration values are not derived from bandwidth calculations.

## Test and Build Signals
- This file is not listed in the scoped Makefiles here; it is expected to be pulled by the broader DCE110 build rules.
- Good validation signals are successful AMD DC kernel compilation, underlay video-plane flips, 420 luma/chroma address programming, rotation tests, and watermark programming under stutter/NB p-state scenarios.
- No tests were run for this research pass.
