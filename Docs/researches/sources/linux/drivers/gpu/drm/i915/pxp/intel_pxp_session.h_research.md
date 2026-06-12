# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp_session.h

## Purpose
Declares PXP session management initialization and termination APIs with non-PXP stubs.

## Important APIs/data structures
Forward declares `struct intel_pxp`. Exposes `intel_pxp_session_management_init()` and `intel_pxp_terminate(struct intel_pxp *, bool post_invalidation_needs_restart)`.

## Control flow
Compile-time conditionals select real declarations or no-op inline stubs. The boolean argument tells the implementation whether post-termination recovery should recreate the arb session.

## Dependencies
Includes Linux types and depends on `CONFIG_DRM_I915_PXP`.

## Integration points
Used by PXP core, IRQ, PM, and debug paths to route all session events through one lifecycle implementation.

## Risks
Callers in non-PXP builds silently no-op. In PXP builds, the caller must set termination-in-progress state before some teardown paths as expected by the implementation.

## Test/build signals
Build catches prototype mismatch. Runtime completion and session work behavior validates implementation use.
