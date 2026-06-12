# Research: sources/linux/drivers/gpu/drm/i915/display/intel_cursor.h

## Purpose
This header declares the i915 cursor plane lifecycle and configuration entry points. It is the small public interface used by display initialization and cleanup code to create cursor planes, initialize cursor mode limits, and finish deferred cursor unpin work.

## Important APIs and Data Structures
- `intel_cursor_plane_create(struct intel_display *display, enum pipe pipe)` creates a DRM cursor plane for one pipe and returns `struct intel_plane *`.
- `intel_cursor_unpin_work(struct kthread_work *base)` is the deferred vblank work callback that unpins a previous cursor framebuffer state.
- `intel_cursor_mode_config_init(struct intel_display *display)` fills `drm_mode_config` cursor size limits based on platform generation.
- Forward declarations cover `enum pipe`, `struct intel_display`, `struct intel_plane`, and `struct kthread_work`.

## Control Flow
- This file has no executable flow; it only declares functions.
- Initialization code calls `intel_cursor_mode_config_init()` before exposing mode-config cursor dimensions and calls `intel_cursor_plane_create()` per pipe.
- Deferred vblank work reaches `intel_cursor_unpin_work()` through the kernel work callback type.

## Dependencies
- The header avoids direct includes and relies on forward declarations.
- The implementation depends on DRM plane, vblank work, framebuffer pinning, and i915 display state internals.

## Integration Points
- Display mode-config setup uses the size initialization API.
- Plane creation code uses the create API to attach cursor planes to pipes.
- The legacy cursor fast path schedules `intel_cursor_unpin_work()` after a vblank when an old cursor buffer must remain pinned temporarily.

## Risks
- Because the work callback accepts only `struct kthread_work *`, it relies on the implementation's container layout for `struct intel_plane_state`.
- Callers must respect initialization order: cursor mode limits should be configured before userspace observes plane capabilities.
- Prototype changes affect display setup code and any worker scheduling path.

## Test and Build Signals
- Build signal is clean inclusion wherever cursor setup and deferred unpin work are referenced.
- Runtime signals are successful cursor plane creation for each active pipe and correct mode-config cursor width/height values for the platform.
- Deferred unpin behavior can be validated by cursor framebuffer swaps across vblank.
