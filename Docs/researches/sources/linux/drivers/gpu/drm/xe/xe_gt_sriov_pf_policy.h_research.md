# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_policy.h

## Purpose
Declares the PF GT policy API for GuC SR-IOV scheduling behavior and scheduler group support.

## Important APIs/data structures
Includes `xe_gt_sriov_pf_policy_types.h`, declares setters/getters for three basic policies, scheduler group capability/mode helpers, `init`, `sanitize`, `reprovision`, and `print`.

## Control flow
Callers generally initialize after engines are known, set policies through debugfs/provisioning paths, reprovision after reset, and query support before exposing or applying scheduler group controls.

## Dependencies
Forward-declares `struct xe_gt` and `struct drm_printer`; implementation depends on GuC KLV and scheduler ABI.

## Integration points
Used by PF debugfs, reset/reprovision flows, and code that needs to know whether multiple scheduler groups are enabled.

## Risks
Policy setters have side effects in firmware, not just cached state updates. Callers must expect negative errno from GuC communication or policy precondition failures.

## Test/build signals
Compile coverage should catch enum signature changes; runtime debugfs writes are the main visible policy test surface.
