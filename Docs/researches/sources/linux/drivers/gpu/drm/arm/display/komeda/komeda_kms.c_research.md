# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/komeda_kms.c

## Purpose
This file attaches Komeda hardware to the DRM KMS core. It defines the DRM driver, IRQ bridge, mode-config callbacks, atomic check/commit behavior, GEM dumb-buffer pitch policy, and device registration lifecycle.

## Important APIs/data structures
Important exported APIs are `komeda_kms_attach()`, `komeda_kms_detach()`, and `komeda_kms_shutdown()`. Internal pieces include `komeda_kms_driver`, `komeda_kms_irq_handler()`, `komeda_kms_check()`, `komeda_kms_commit_tail()`, and `komeda_kms_atomic_commit_hw_done()`.

## Control flow
Attach allocates a managed DRM device, stores `komeda_dev` in `dev_private`, initializes mode config, adds private objects, planes, vblank handling, CRTCs, writeback connectors, resets mode config, requests IRQ, initializes polling, and registers the DRM device. Atomic check runs modeset checks, adds affected planes for each changed CRTC, normalizes z-position with Komeda split-plane rules, then runs DRM plane checks. Commit tail disables old modes, commits active planes, enables new modes, flushes hardware and waits for flip completion, waits for DRM flip done, and cleans up planes.

## Dependencies
It depends on DRM atomic helpers, GEM DMA helpers, fbdev DMA helpers, vblank support, probe helpers, Linux interrupt APIs, Komeda device, framebuffer, and KMS headers.

## Integration points
The platform driver calls attach/detach/shutdown. The IRQ handler delegates hardware event decoding to chip callbacks, then event printing and CRTC event handling. Mode config uses `komeda_fb_create()` and generic atomic commit.

## Risks
Z-position normalization forbids duplicate zpos and reserves an extra slot for layer-split planes, which can surprise userspace if not tested. Commit completion depends on FLIP events from hardware; missing interrupts lead to timeouts. Attach cleanup must unwind private objects and mode config on each failure path.

## Test/build signals
Signals include DRM device registration, dumb-buffer creation with bus-width aligned pitch, successful atomic commits, correct vblank/flip events, and clean detach/shutdown.
