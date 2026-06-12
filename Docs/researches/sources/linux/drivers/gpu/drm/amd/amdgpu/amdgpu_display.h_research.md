# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_display.h

## Purpose
`amdgpu_display.h` declares common AMDGPU display helpers and provides macro wrappers around hardware display function pointers in `adev->mode_info.funcs`. It is the shared interface used by display, DMA-buf, KMS, and panic paths.

## Important APIs and Data Structures
- Macro wrappers include `amdgpu_display_vblank_get_counter`, backlight setters/getters, HPD sense/polarity/GPIO access, bandwidth update, page flip, scanout position query, encoder add, and connector add.
- Public helpers declare hotplug work, display priority updates, scanout-supported BO domains, user framebuffer creation, AMD modifier format lookup, suspend/resume helpers, and panic scanout buffer retrieval.
- ABM constants define property values: `ABM_SYSFS_CONTROL`, `ABM_LEVEL_OFF`, `ABM_LEVEL_MIN`, `ABM_LEVEL_BIAS_MIN`, `ABM_LEVEL_BIAS_MAX`, and `ABM_LEVEL_MAX`.

## Control Flow
- Higher-level code calls the macros to dispatch into the active display backend installed in `adev->mode_info.funcs`.
- DRM mode config calls `amdgpu_display_user_framebuffer_create()` through `amdgpu_mode_funcs` in the `.c` file.
- Suspend/resume paths call `amdgpu_display_suspend_helper()` and `amdgpu_display_resume_helper()`.
- DRM panic support asks `amdgpu_display_get_scanout_buffer()` for a writable scanout mapping or callback.

## Dependencies
- Includes `<drm/drm_panic.h>` for `struct drm_scanout_buffer`.
- Requires AMDGPU core structures and DRM types to be visible to users of the header.
- Macro wrappers depend on `adev->mode_info.funcs` being non-null and fully populated by the display backend.

## Integration Points
- Display backends implement the function table that these macros dispatch through.
- `amdgpu_dma_buf.c` uses `amdgpu_display_supported_domains()` for CPU access migration decisions.
- KMS setup and userspace framebuffer creation integrate through `amdgpu_display_user_framebuffer_create()` and `amdgpu_lookup_format_info()`.
- Panic display integrates through `amdgpu_display_get_scanout_buffer()`.

## Risks
- The macros do not perform null checks, so they are only safe after display function pointers are initialized.
- Macro wrappers evaluate arguments inside a function-call expression; callers should avoid side-effect-heavy arguments.
- ABM numeric values are ABI-facing once exposed as DRM property enums and must remain consistent with userspace expectations.

## Test and Build Signals
- Build failures here usually indicate missing DRM type declarations or mismatched function signatures in `mode_info.funcs`.
- Runtime signals include successful vblank/page-flip/HPD calls through the backend and valid ABM property exposure on supported DC panels.
- Panic display tests should confirm `amdgpu_display_get_scanout_buffer()` can provide a usable `drm_scanout_buffer` for supported framebuffer layouts.
