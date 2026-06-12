# Research: sources/linux/drivers/gpu/drm/i915/i915_overlay.c

## Purpose
This file implements the legacy i915 overlay-plane backend exposed to display code through an overlay interface. It manages overlay register storage, frontbuffer tracking, buffer pinning, and command submission for overlay on/continue/off flows.

## Important APIs and Data Structures
`struct i915_overlay` stores the i915 device, kernel context, current and old VMAs, current frontbuffer, register backing object, mapped register memory, flip address, frontbuffer bits, and an `i915_active` tracker for the last flip. The exported object is `i915_display_overlay_interface`.

## Control Flow
Setup allocates overlay state, uses RCS0's kernel context, initializes the active tracker, and allocates a stolen or internal page for overlay registers. Enabling and flipping allocate requests on the kernel context and emit `MI_OVERLAY_FLIP` commands. `i915_overlay_flip_prepare()` updates frontbuffer tracking and defers release of the old VMA until the flip retires. Disabling emits a continue flip, waits for idle, emits an off flip, and completes cleanup in the active-retire callback. Release and recovery paths wait for pending flips or directly release the old VMA when hardware no longer reports a pending overlay flip.

## Dependencies
The file depends on GEM object allocation/pinning, GGTT offsets, request/ring command emission, active tracking, frontbuffer tracking, display-parent interface types, PCI config helpers for i830 workarounds, and overlay register/command definitions.

## Integration Points
Display overlay code calls the interface methods for setup, cleanup, on/off, continuation, reset, object lookup, and framebuffer pin/unpin. It stores state in `drm_i915_private->overlay`.

## Risks
The old VMA must not be unpinned before the hardware has consumed the flip. Interruptions are recovered by waiting for `last_flip` to guarantee forward progress. i830 clock-gating workarounds touch PCI config and display clock registers. Tiled buffers are rejected for overlay images. Cleanup assumes modeset teardown has already disabled hardware.

## Test/Build Signals
Runtime signals include successful legacy overlay setup, flip sequencing, disable without hangs, frontbuffer invalidation, signal interruption recovery, and i830-specific clock-gating coverage. Build requires legacy overlay display interface and GEM request support.
