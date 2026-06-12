# Research: sources/linux/drivers/gpu/drm/i915/display/intel_color.c

## Purpose
`intel_color.c` implements i915 display color management for pipe and plane pipelines across GMCH, PCH-split, and newer display generations. It validates atomic color state, assigns CRTC LUT/CSC blobs to hardware stages, programs/readbacks LUTs, CSC matrices, 3D LUTs, and generation-specific mode registers, and selects a `struct intel_color_funcs` vtable during display initialization.

## Important APIs/Data Structures
- `struct intel_color_funcs` is the per-generation dispatch table for `color_check`, no-arm/arm commits, post-update work, LUT load/read/equality, CSC readout, config readout, and optional plane CSC/LUT programming.
- Public entry points include `intel_color_init_hooks()`, `intel_color_init()`, `intel_color_crtc_init()`, `intel_color_check()`, `intel_color_prepare_commit()`, `intel_color_commit_noarm()`, `intel_color_commit_arm()`, `intel_color_load_luts()`, `intel_color_modeset()`, `intel_color_get_config()`, `intel_color_lut_equal()`, `intel_color_assert_luts()`, and plane pipeline functions.
- The file manipulates `intel_crtc_state` fields such as `hw.gamma_lut`, `hw.degamma_lut`, `hw.ctm`, `pre_csc_lut`, `post_csc_lut`, `gamma_mode`, `csc_mode`, `gamma_enable`, `csc_enable`, `wgc_enable`, `cgm_mode`, `limited_color_range`, `dsb_color`, and plane color blobs.
- Internal helpers encode and decode `drm_color_lut`, `drm_color_lut32`, and `drm_color_ctm` data into register-specific fixed point formats.
- Static matrix constants cover identity, limited range, and RGB-to-YCbCr CSC programming for ILK-style CSC hardware; CHV and VLV have their own CSC formats.

## Control Flow
- Initialization calls `intel_color_init_hooks()` to choose the generation vtable, `intel_color_init()` to create GLK linear degamma support when needed, and `intel_color_crtc_init()` to expose DRM color-management properties on each CRTC.
- Atomic validation enters `intel_color_check()`, marks color changes from C8 plane transitions, and delegates to generation-specific checkers (`i9xx_color_check`, `vlv_color_check`, `chv_color_check`, `ilk_color_check`, `ivb_color_check`, `glk_color_check`, `icl_color_check`).
- Checkers validate LUT sizes and monotonicity via DRM helpers, reject unsupported combinations such as YCbCr plus CTM on older hardware, compute `gamma_mode`/`csc_mode`, assign pre/post CSC LUT blobs, prepare CSC matrices, and add affected planes when plane control bits must change.
- Commit has separate paths: `intel_color_prepare_commit()` can pre-load LUT updates into a DSB, `intel_color_commit_noarm()` writes non-arming double-buffered registers, `intel_color_commit_arm()` writes arming registers, `intel_color_post_update()` handles workarounds, and `intel_color_load_luts()` handles single-buffered LUT loading when DSB is not used.
- Readback paths reconstruct software state from hardware registers through `intel_color_get_config()`, generation `read_luts()`, and optional `read_csc()` hooks. Equality checks use generation-aware tolerances and special-case missing C8 readout.
- Plane color pipeline programming on newer platforms loads plane CSC, pre/post CSC LUTs, and optional 3D LUT data through DSB-aware register writes.

## Dependencies
- Depends on DRM color structures and helpers (`drm_color_lut`, `drm_color_lut32`, `drm_color_ctm`, `drm_property_blob`, LUT validation/extraction helpers).
- Uses i915 display state and MMIO APIs from `intel_display_types.h`, `intel_de.h`, `intel_dsb.h`, `intel_vrr.h`, `i9xx_plane_regs.h`, `skl_universal_plane.h`, and `skl_universal_plane_regs.h`.
- Register definitions come primarily from `intel_color_regs.h` plus plane register headers.
- Relies on platform capability macros such as `DISPLAY_VER()`, `HAS_GMCH()`, `HAS_DOUBLE_BUFFERED_LUT()`, and output format/state helpers.

## Integration Points
- Called by CRTC initialization to advertise DRM color properties and by atomic modeset/fastset paths to validate and program color state.
- Interacts with plane state updates when pipe gamma/CSC enable bits affect plane control programming, especially before SKL.
- Uses Display State Buffer infrastructure to avoid long MMIO sequences in vblank-sensitive commits.
- Supplies plane color operation programming for the UAPI color pipeline created in `intel_color_pipeline.c`.
- Hardware state checker and resume paths depend on readback/equality helpers to compare desired and actual color state.

## Risks
- The file encodes many generation-specific register formats; off-by-one LUT sizes, wrong index reset, or wrong fixed-point conversion can corrupt colors or fail hardware state checks.
- DSB and vblank ordering are sensitive: non-arming and arming writes must latch together, and single-buffered LUT writes can tear if scheduled incorrectly.
- Several paths intentionally work around hardware quirks, including palette anti-collision, GLK linear degamma for CSC-only cases, CHV CGM CSC always-on behavior, and ICL post-update read workarounds.
- Limited-range and RGB/YUV handling resize or synthesize LUTs; blob lifetime mistakes or incorrect range mapping could cause leaks or color regressions.
- 3D LUT support is limited to selected pipes/platforms and shares hardware in ways the UAPI cannot fully express.

## Test/Build Signals
- Build coverage requires this file to compile with all referenced platform hooks and register macros; missing vtable functions or stale struct fields will fail at compile time.
- Runtime signals include DRM debug messages from invalid LUT sizes, unsupported color combinations, 3D LUT readiness failures, and hardware state checker LUT/CSC mismatches.
- KMS color-management tests should exercise legacy gamma, degamma plus gamma, CTM, limited range, C8 planes, YCbCr output, DSB and non-DSB commits, and plane color operations on HDR planes.
