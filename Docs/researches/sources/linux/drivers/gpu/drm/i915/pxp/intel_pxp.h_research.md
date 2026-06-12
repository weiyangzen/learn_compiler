# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp.h

## Purpose
Declares the public PXP subsystem API for support checks, lifecycle, session control, key checks, and invalidation.

## Important APIs/data structures
Forward declares `struct intel_pxp`, `struct drm_i915_private`, and `struct drm_gem_object`. Public functions include `intel_pxp_is_supported/enabled/active()`, init/fini, HW init/fini, readiness, start/end, key checking, and invalidation.

## Control flow
This header provides declarations only. Callers use predicates before invoking lifecycle or key operations, and implementation-side control flow is in `intel_pxp.c`.

## Dependencies
Includes Linux errno and types. It keeps dependencies light through forward declarations.

## Integration points
Included by PXP submodules, PM code, command/session code, HuC authentication helpers, debugfs, and external i915 users of PXP status.

## Risks
The header exposes `intel_pxp_tee_end_arb_fw_session()` even though it is implemented in the TEE module, so build configuration must keep prototypes and objects aligned.

## Test/build signals
Compile/link failures catch missing implementations under PXP build options. Runtime support predicates gate behavior when the subsystem is absent or partially initialized.
