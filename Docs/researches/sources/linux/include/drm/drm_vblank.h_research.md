# Research: sources/linux/include/drm/drm_vblank.h

## Purpose
`drm_vblank.h` declares DRM vertical blanking tracking, event delivery, timestamping, wait, enable/disable, timer, and vblank-work support interfaces.

## Important APIs/Data Structures
Core structures are `struct drm_pending_vblank_event`, `struct drm_vblank_crtc_config`, `struct drm_vblank_crtc_timer`, and `struct drm_vblank_crtc`. The CRTC state tracks waitqueues, disable timers, seqlock-protected count/time, refcounts, wrap handling, max hardware counter, modeset state, timing constants, cached hardware mode, config, enabled state, worker and pending work list, and vblank timer. APIs cover initialization, count/time reads, next vblank, event send/arm/set, handle vblank, get/put refs, wait one vblank, off/reset/on/restore, timestamp constants, waitqueue access, max counter, timer start/cancel/timeout, and helper timestamp functions.

## Control Flow
Drivers initialize vblank tracking per CRTC, enable vblank interrupts or timers when users/events need them, call handle functions from interrupt or timer paths, and deliver queued events when target sequence numbers are reached. Refcounting controls delayed interrupt disable. Seqlocks protect consistent count/time reads.

## Dependencies
The header depends on seqlocks, hrtimers, IDR, poll, kthreads, DRM file events, and display modes.

## Integration Points
Vblank is central to page flips, atomic commits, wait-vblank IOCTLs, sequence events, timestamp helpers, CRTC mode timing, and `drm_vblank_work.h`.

## Risks
The header warns not to read the counter directly because memory ordering relies on helper barriers. Hardware counter wrap, modeset transitions, disabled interrupts, timer fallback, and refcount leaks can all cause missed events or bad timestamps.

## Test/Build Signals
Tests should cover vblank init, interrupt handling, event sequencing, get/put balance, off/on around modesets, timestamp accuracy, max-counter wrap, waitqueue wakeups, timer fallback, and next-vblank calculations.
