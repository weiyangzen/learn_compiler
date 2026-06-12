# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_mem_input.c

## Purpose
`dce_mem_input.c` implements the DCE memory input block that feeds display planes from graphics memory. It programs surface format, tiling, pitch, dimensions, rotation, PTE virtual memory controls, watermarks, DMIF buffer allocation, surface addresses, and flip state through the generic `mem_input_funcs` interface.

## Important APIs/Data Structures
- Local `struct pte_setting` and the `pte_settings[tiling][bpp]` table map tiling and bits-per-pixel to page geometry and PTE request policy.
- Helpers `get_mi_bpp()`, `get_mi_tiling()`, and `is_vert_scan()` derive PTE programming inputs from surface format, tiling info, and rotation.
- Watermark helpers program urgency, NB/P-state, stutter exit, and DCE120 stutter entry marks.
- Surface helpers: `program_tiling()`, `program_size_and_rotation()`, SI-only `dce60_program_size()`, `program_grph_pixel_format()`, and `dce_mi_clear_tiling()`.
- DMIF helpers: `get_dmif_switch_time_us()`, `dce_mi_allocate_dmif()`, and `dce_mi_free_dmif()`.
- Address/flip helpers: `program_pri_addr()`, `program_sec_addr()`, `dce_mi_program_surface_flip_and_addr()`, and `dce_mi_is_flip_pending()`.
- Function tables: `dce_mi_funcs`, SI-only `dce60_mi_funcs`, `dce112_mi_funcs`, and `dce120_mi_funcs`.
- Constructors: `dce_mem_input_construct()`, SI-only `dce60_mem_input_construct()`, `dce112_mem_input_construct()`, and `dce120_mem_input_construct()`.

## Control Flow
Construction stores context, instance, register table, shift table, mask table, and selects the generation-specific `mem_input_funcs`. Surface programming enables graphics, writes tiling fields based on available masks, programs dimensions/rotation, and then programs graphics pixel format for non-video formats. PTE VM programming derives page size and minimum-PTE thresholds from format/tiling/rotation and writes DVMM registers.

Watermark programming differs by generation: base DCE programs A/D sets, DCE112/DCE120 program A/B/C/D sets, and DCE120 also programs urgent-level and stutter-entry fields. DMIF allocation sets the requested buffer count, waits for allocation completion, programs pixel duration, and optionally applies a single-head read request workaround. Flip programming locks updates, chooses primary or stereo address programming, updates request/current address bookkeeping, and unlocks updates.

## Dependencies
- Includes `dce_mem_input.h`, `reg_helper.h`, and `basics/conversion.h`.
- Uses generic `struct mem_input`, `struct mem_input_funcs`, plane address/size/tiling types, `enum surface_pixel_format`, `enum dc_rotation_angle`, `struct dce_watermarks`, and display debug flags.
- Relies on register helper macros `REG_UPDATE`, `REG_SET`, `REG_GET`, and `REG_WAIT`.
- SI behavior is conditionally compiled with `CONFIG_DRM_AMD_DC_SI`.

## Integration Points
- Plane programming code calls this through the generic memory input interface when assigning a surface to a DCE pipe.
- Watermark calculations computed elsewhere are committed to DMIF/DCP registers here.
- Flip state integrates with upper plane address tracking through `mem_input->request_address` and `mem_input->current_address`.
- DCE resource construction selects the generation constructor to install the correct watermark and surface config callbacks.

## Risks
- Register programming is driven by mask presence to distinguish GFX6/GFX8/GFX9 tiling; wrong masks cause wrong tiling fields to be programmed.
- The visible source contains duplicated text in `program_size_and_rotation()` around `REG_SET(GRPH_PITCH, 0,`, which is a compile-time risk in this snapshot.
- `get_dmif_switch_time_us()` tests `if (!h_total || v_total || !pix_clk_khz)`, which treats any nonzero `v_total` as a fallback condition; that appears suspicious because it prevents normal frame-time calculation for valid modes.
- Address programming skips zero addresses but still updates `request_address`, so callers must avoid treating a skipped zero-address write as a successful hardware flip.
- DCE60 lacks hardware rotation and uses a separate size path; shared callers must not expect rotation to work on that generation.
- Unsupported formats only emit `DC_ERR` and continue with default register values, so bad format selection may fail visually rather than structurally.

## Test/Build Signals
- Build coverage should include DCE60, base DCE, DCE112, and DCE120 constructor variants.
- Runtime validation comes from plane enable, format/tiling combinations, rotation cases, stereo flips, immediate vs retrace flips, watermark updates, and DMIF allocation waits.
- Debug flags such as `disable_stutter` change watermark programming and should be covered in display bring-up tests.
