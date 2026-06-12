# Research: sources/linux/drivers/gpu/drm/drm_vblank.c

## Purpose
This file implements the DRM core vertical blanking subsystem. It maintains per-CRTC software vblank counters, timestamps, wait queues, event delivery, reference-counted interrupt enablement, mode-off/mode-on preservation, legacy and KMS vblank ioctls, and an hrtimer fallback for hardware without real vblank IRQs.

## Important APIs/Data Structures
Key exported APIs include `drm_vblank_init`, `drm_crtc_vblank_get`, `drm_crtc_vblank_put`, `drm_crtc_wait_one_vblank`, `drm_crtc_vblank_off`, `drm_crtc_vblank_on`, `drm_crtc_vblank_reset`, `drm_crtc_set_max_vblank_count`, `drm_crtc_vblank_restore`, `drm_handle_vblank`, `drm_crtc_handle_vblank`, sequence ioctls, and timer helpers. The central state is `struct drm_vblank_crtc`, reached through `drm_crtc_vblank_crtc`, with `count`, `time`, `last`, `enabled`, `refcount`, `inmodeset`, timestamping constants, disable timer, hrtimer state, wait queue, seqlock, and pending vblank work. Global locks are `drm_device.vbl_lock`, `vblank_time_lock`, and `event_lock`.

## Control Flow
Initialization allocates `dev->vblank`, initializes locks, per-pipe timers, seqlocks, wait queues, and vblank worker state. Reference acquisition increments `refcount`; the first user calls the driver `enable_vblank` hook, updates counters, and marks the pipe enabled. Release decrements the count and either leaves IRQs on, disables immediately, or arms a delayed disable timer depending on config.

Interrupt handlers call `drm_handle_vblank`, which locks event and timestamp state, updates the vblank count using hardware counters or timestamp-derived frame deltas, wakes waiters, delivers pending events, queues due vblank work, and optionally disables instant-off IRQs after delivery. `drm_crtc_vblank_off` disables and saves counters during modesets, prematurely sends queued events, cancels pending vblank work, and flushes the worker. `drm_crtc_vblank_on_config` drops the modeset guard ref, resets timestamps, and re-enables IRQs when needed. The ioctls translate legacy CRTC selectors or object IDs into CRTC indexes, compute absolute or relative target sequences, and either wait synchronously or queue a DRM event.

## Dependencies
The file depends on DRM CRTC, framebuffer, managed-resource, helper-vtable, event, tracing, and vblank interfaces. Driver callbacks provide `enable_vblank`, `disable_vblank`, `get_vblank_counter`, `get_vblank_timestamp`, and optionally scanout position via helper callbacks. The hrtimer path depends on `struct drm_crtc_helper_funcs.handle_vblank_timeout` or falls back to `drm_crtc_handle_vblank`.

## Integration Points
Display drivers call `drm_vblank_init` during setup, `drm_crtc_handle_vblank` from IRQ handlers, and `drm_crtc_vblank_on/off/reset` around CRTC enable/disable or suspend/resume. Atomic/page-flip paths use `drm_crtc_arm_vblank_event` or `drm_crtc_send_vblank_event`. Userspace reaches this code through `DRM_IOCTL_WAIT_VBLANK`, `DRM_IOCTL_CRTC_GET_SEQUENCE`, and `DRM_IOCTL_CRTC_QUEUE_SEQUENCE`.

## Risks
Most risks are concurrency and hardware-timing related: stale hardware counters, counter wrap, redundant interrupts, races with modesets, unsafe use of `drm_crtc_arm_vblank_event` when hardware commit and vblank IRQ can race, and timestamp failures causing delayed invalid timestamps. Lock ordering across `event_lock`, `vbl_lock`, `vblank_time_lock`, hrtimers, and workers is critical. Misconfigured `max_vblank_count`, frame duration, or `disable_immediate` can produce wrong sequence numbers or missed-event accounting.

## Test/Build Signals
Build coverage requires DRM core symbols and driver callback declarations. Runtime signals include vblank wait ioctl success, event delivery timestamps, sequence ioctls, page-flip completion, debug traces, warnings on invalid CRTC indexes, timeout warnings from `drm_crtc_wait_one_vblank`, and hrtimer fallback behavior for drivers using vblank timers.
