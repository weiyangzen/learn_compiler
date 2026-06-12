# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_display.c

## Purpose
`amdgpu_display.c` implements common display glue shared by AMDGPU display backends. It handles hotplug work, legacy page flips, framebuffer creation and validation, format modifier conversion, display properties, scaling fixups, scanout position queries, suspend/resume display buffer pinning, and panic scanout buffer access.

## Important APIs and Data Structures
- Public functions include `amdgpu_display_hotplug_work_func()`, `amdgpu_display_crtc_page_flip_target()`, `amdgpu_display_crtc_set_config()`, `amdgpu_display_print_display_setup()`, `amdgpu_display_ddc_probe()`, `amdgpu_display_supported_domains()`, `amdgpu_lookup_format_info()`, `amdgpu_display_user_framebuffer_create()`, `amdgpu_display_modeset_create_props()`, `amdgpu_display_update_priority()`, `amdgpu_display_crtc_scaling_mode_fixup()`, `amdgpu_display_get_crtc_scanoutpos()`, `amdgpu_display_crtc_idx_to_irq_type()`, `amdgpu_crtc_get_scanout_position()`, `amdgpu_display_suspend_helper()`, `amdgpu_display_resume_helper()`, and `amdgpu_display_get_scanout_buffer()`.
- `amdgpu_mode_funcs` exports `.fb_create = amdgpu_display_user_framebuffer_create`.
- `amdgpu_fb_funcs` and `amdgpu_fb_funcs_atomic` provide framebuffer operations, with atomic dirtyfb support through `amdgpu_dirtyfb()`.
- Local format tables `dcc_formats[]` and `dcc_retile_formats[]` describe extra DCC planes for AMD modifiers.
- Page-flip scheduling uses `struct amdgpu_flip_work`, fences, delayed work, unpin work, and CRTC `pflip_status`.

## Control Flow
- Hotplug IRQ code schedules `amdgpu_display_hotplug_work_func()`, which locks mode config, calls connector hotplug handlers, then emits a DRM HPD event.
- `amdgpu_display_crtc_page_flip_target()` allocates flip work, references the old BO, reserves and pins the new BO, allocates GART backing, collects write fences, updates CRTC state under `event_lock`, and starts `amdgpu_display_flip_work_func()`. The work waits for fences and vblank timing, issues the backend page flip, then marks submitted. Unpin cleanup runs separately.
- Framebuffer creation starts in `amdgpu_display_user_framebuffer_create()`, rejects unusable imported DMA-bufs, allocates `amdgpu_framebuffer`, and calls verification/init helpers. `amdgpu_display_framebuffer_init()` reads BO tiling/TMZ/DCC metadata, converts legacy tiling flags to DRM format modifiers when needed, verifies plane sizes and alignment, and duplicates object references across planes.
- Modifier conversion maps legacy tiling flags into AMD modifiers for GFX9-GFX11 and GFX12, including DCC and retile metadata when available.
- Suspend disables polling and display power, then unpins cursor and non-fb-helper scanout BOs. Resume repins cursors, restores modes, re-enables DPMS, and restarts polling.
- Panic scanout access either maps CPU-accessible BO memory or installs an MMIO `set_pixel` callback for no-CPU-access VRAM 32-bit framebuffers.

## Dependencies
- Depends on DRM KMS, CRTC helpers, damage helpers, GEM framebuffer helpers, EDID/DDC helpers, vblank helpers, dma-fence, runtime PM, and TTM BO mapping.
- Depends on AMDGPU BO, CRTC, connector, encoder, tiling, mode info, and backend function hooks in `adev->mode_info.funcs`.
- Uses AMD format modifier macros, GC version checks, and AMDGPU tiling flag accessors.

## Integration Points
- Display backends call or populate `adev->mode_info.funcs` for hardware-specific vblank, HPD, page flip, scanout position, encoder, connector, bandwidth, and backlight behavior.
- DRM core uses `amdgpu_mode_funcs` for framebuffer creation and the framebuffer funcs for lifetime and dirtyfb behavior.
- PRIME/DMA-buf code depends on `amdgpu_display_supported_domains()` when deciding CPU access or scanout-compatible placement.
- Panic handling integrates via `drm_scanout_buffer` and `drm_panic.h`.

## Risks
- Page flip paths combine BO reservation, pinning, fence callbacks, vblank timing, and event-lock-protected CRTC state; missed cleanup can leak BO references, fences, or pins.
- Modifier conversion is hardware-version sensitive. Incorrect GFX version, pipe/packer bits, DCC offsets, or retile metadata can expose invalid framebuffer layouts to userspace.
- Framebuffer verification assumes all planes share the same BO and checks object size/offset/pitch carefully; new formats or modifiers need matching validation logic.
- Suspend/resume unpins and repins only selected buffers, so virtual display and fb-helper exceptions must remain correct.
- Panic scanout MMIO writing supports only a narrow no-CPU-access VRAM 32-bit case.

## Test and Build Signals
- Build signals include successful compilation with DRM KMS helpers, TTM, AMD format modifier macros, and conditional `CONFIG_DRM_AMD_DC` code.
- Runtime signals include successful hotplug uevents, page flip completion without `AMDGPU_FLIP_*` stalls, valid `getfb2` modifiers, and absence of framebuffer validation errors in DRM debug logs.
- Tests should exercise imported DMA-buf framebuffer rejection/acceptance by domain, linear and tiled modifiers, DCC and DCC retile formats, GFX12 DCC flags, suspend/resume cursor pinning, and panic scanout buffer setup.
