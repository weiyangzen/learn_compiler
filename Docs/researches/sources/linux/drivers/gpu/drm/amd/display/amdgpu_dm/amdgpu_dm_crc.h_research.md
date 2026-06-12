# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_crc.h

## Purpose

`amdgpu_dm_crc.h` declares AMDGPU DM CRTC CRC source types, debugfs CRC callbacks, and secure-display CRC-window state and callbacks. It is the feature-gated interface between CRTC/IRQ code and the CRC implementation.

## Important APIs and Data Structures

`enum amdgpu_dm_pipe_crc_source` defines CRC source values: none, CRTC, CRTC with dither, DPRX, DPRX with dither, max, and invalid.

`amdgpu_dm_is_valid_crc_source` returns true for enabled source values between `NONE` and `MAX`.

Under `CONFIG_DEBUG_FS`, the header declares `amdgpu_dm_crtc_configure_crc_source`, `amdgpu_dm_crtc_set_crc_source`, `amdgpu_dm_crtc_verify_crc_source`, `amdgpu_dm_crtc_get_crc_sources`, and `amdgpu_dm_crtc_handle_crc_irq`. Without debugfs, most callbacks become `NULL` or no-op macros for use in DRM CRTC function tables and IRQ call sites.

Under `CONFIG_DRM_AMD_SECURE_DISPLAY`, it defines `MAX_CRTC`, `enum secure_display_mode`, `struct phy_id_mapping`, `struct crc_data`, `struct crc_info`, `struct crc_window_param`, `struct secure_display_crtc_context`, and `struct secure_display_context`.

Secure-display APIs are `amdgpu_dm_crc_window_is_activated`, `amdgpu_dm_crtc_handle_crc_window_irq`, and `amdgpu_dm_crtc_secure_display_create_contexts`; they become empty macros when secure display is not built.

## Control Flow

This header has minimal inline control flow. `amdgpu_dm_is_valid_crc_source` is the key predicate used before enabling CRC capture, keeping vblank references, and reporting CRC values.

The preprocessor controls which hooks exist. In a debugfs build, DRM CRTC functions can call real CRC handlers. In a non-debugfs build, the CRTC function-table members resolve to `NULL`, and IRQ handlers compile away calls to `amdgpu_dm_crtc_handle_crc_irq`.

For secure display, the header defines state that is created during device initialization and later consumed by secure-display IRQ and deferred work paths.

## Dependencies

The header forward declares `struct drm_crtc` and `struct dm_crtc_state`. Secure-display structures also rely on `struct amdgpu_device`, `struct work_struct`, `spinlock_t`, `struct drm_crtc`, and `struct crc_window`, which must be available through including contexts.

It depends on `MAX_CRC_WINDOW_NUM` being defined by included secure-display/DC headers before secure-display structures are used.

Feature availability depends on `CONFIG_DEBUG_FS` and `CONFIG_DRM_AMD_SECURE_DISPLAY`.

## Integration Points

`amdgpu_dm.h` includes this header so `struct amdgpu_display_manager` can embed `struct secure_display_context` when secure display is enabled.

`amdgpu_dm_crc.c` implements the declared functions and fills the secure-display structures.

`amdgpu_dm_crtc.c` uses the CRC callback macros in `drm_crtc_funcs` and checks secure-display CRC-window activity before allowing panel self-refresh features.

IRQ handling paths can call the no-op secure-display macros unconditionally when the build flag is absent.

## Risks

The non-debugfs macros change function availability, not just behavior. Code outside the expected CRTC function-table context must handle `NULL` callbacks correctly.

The secure-display no-op macro `amdgpu_dm_crc_window_is_activated(x)` expands without a value when secure display is disabled. Call sites that need a boolean must be guarded by `CONFIG_DRM_AMD_SECURE_DISPLAY`, as `amdgpu_dm_crtc.c` does.

`MAX_CRTC` is set to 6 for secure-display PHY mapping. Hardware or platform assumptions above that count would need coordinated changes.

The secure-display structures mix IRQ-updated state, workqueue state, and PSP/DC integration state. Locking discipline is defined in the implementation and must be preserved by any new users.

## Test and Build Signals

Build matrix coverage should include debugfs and secure-display on/off combinations. The key compile signal is that CRTC function-table initialization still works when callbacks are `NULL`.

Runtime debugfs signals are available CRC source names, successful source verification, and three CRC values per sample.

Secure-display runtime signals include context allocation for each CRTC, initialized work items, ROI state updates, and CRC-window IRQ handling only when secure display is enabled.
