# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn32/display_mode_vba_32.h

## Purpose
This header exposes the public DCN 3.2 VBA entry points and constants used by the DCN32 display mode implementation. It keeps the external interface narrow: callers can request full mode-support evaluation or selected-mode recalculation, while the many hardware-model helper formulas remain private to `display_mode_vba_32.c` and the DCN32 utility layer.

## Important APIs/Data Structures
- Include guard: `__DML32_DISPLAY_MODE_VBA_H__`.
- `void dml32_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib);`: performs full DCN32 validation and system-configuration selection, mutating the supplied `mode_lib->vba` state with support flags and selected outputs.
- `void dml32_recalculate(struct display_mode_lib *mode_lib);`: recalculates derived clocks, DET/swath layout, prefetch timing, watermarks, delivery timing, and performance outputs for an already selected mode.
- `struct display_mode_lib;`: forward declaration used so the prototypes can take `mode_lib` pointers without including the full display-mode-library definition.
- Debug/change-control macros: `__DML_VBA_DEBUG__` and `__DML_VBA_ALLOW_DELTA__` are present but commented out.
- Model constants: `__DML_VBA_MIN_VSTARTUP__`, `__DML_ARB_TO_RET_DELAY__`, `__DML_MIN_DCFCLK_FACTOR__`, `__DML_MAX_VRATIO_PRE__`, `__DML_MAX_BW_RATIO_PRE__`, `__DML_VBA_MAX_DST_Y_PRE__`, `MEM_STROBE_FREQ_MHZ`, `DCFCLK_FREQ_EXTRA_PREFETCH_REQ_MHZ`, and `MEM_STROBE_MAX_DELIVERY_TIME_US`.
- Output-BPP sentinels: `BPP_INVALID` and `BPP_BLENDED_PIPE`.

## Control Flow
The header has no runtime control flow. It supplies compile-time declarations and constants.

The intended caller flow is split into two operations. Use `dml32_ModeSupportAndSystemConfigurationFull()` when the driver or validation layer needs to search voltage states and determine whether a mode is supported. Use `dml32_recalculate()` when a selected DCN32 mode already exists and the dependent timing, clock, watermark, and performance values need to be refreshed.

## Dependencies
- Includes `../display_mode_enums.h` for enum and policy definitions used by the wider DCN32 VBA implementation.
- Depends on the implementation in `display_mode_vba_32.c`.
- Uses only a forward declaration for `struct display_mode_lib`; consumers need the real structure definition from the surrounding DML include stack before dereferencing or allocating it.
- The constants defined here are consumed by the C implementation for VStartup search, prefetch limits, BPP sentinel handling, DCFCLK adjustments, ARB/RET delay, and memory-strobe-related prefetch behavior.

## Integration Points
- This header is the external integration surface for DCN32-specific VBA mode validation and recalculation.
- The functions mutate the supplied `struct display_mode_lib` in place. Integration code prepares SoC/IP/display/link/memory policy inputs in `mode_lib->vba`, calls one of these functions, then reads support, topology, clock, watermark, prefetch, and power-management outputs from the same object.
- The header lets other DCN/DML code select the DCN32 implementation without depending on private helpers such as prefetch, swath, DET, watermark, or stutter-efficiency formulas.
- The constants are part of the DCN32 model contract; changes can affect both validation decisions and selected-mode programming values.

## Risks
- Function signatures have no return code. Callers must inspect fields inside `mode_lib->vba` to determine support status and selected outputs.
- Constants in this header are hardware-model assumptions. Changing them can alter mode support, VStartup selection, prefetch bandwidth, memory-strobe behavior, and minimum DCFCLK calculations.
- The debug and delta macros affect compiled behavior if enabled. They should be treated as model/debug switches, not ordinary logging preferences.
- Because the full `struct display_mode_lib` is only forward-declared here, include-order mistakes can still break consumers that expect the struct definition from this header.
- `BPP_BLENDED_PIPE` uses an all-ones integer sentinel while output BPP calculations otherwise use numeric bit-per-pixel values; code that changes types or comparisons around it must preserve sentinel behavior.

## Test/Build Signals
- Compile signal: files including this header should see the two prototypes and constants without requiring private DCN32 implementation details.
- Link signal: builds must resolve `dml32_ModeSupportAndSystemConfigurationFull` and `dml32_recalculate` from `display_mode_vba_32.c`.
- Behavioral signal: DCN32 validation and recalculation tests should continue to produce expected voltage selection, DPP/MPC/ODM/DSC/FEC state, output BPP, clocks, prefetch timing, immediate flip support, watermarks, and stutter values.
- Header-only changes have no standalone runtime test. Confidence comes from AMDGPU DC/DML compile coverage and mode-validation scenarios that exercise both declared entry points.
