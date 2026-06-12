# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_throttle.h

## Purpose
Declares GT throttle sysfs initialization and throttle reason register query.

## Important APIs/data structures
Exposes `xe_gt_throttle_init(struct xe_gt *)` and `xe_gt_throttle_get_limit_reasons(struct xe_gt *)`.

## Control flow
GT sysfs/frequency setup calls init to add throttle attributes; sysfs show functions and other consumers call `get_limit_reasons` to read masked hardware throttle reasons.

## Dependencies
Uses Linux types and forward-declares `struct xe_gt`.

## Integration points
Connects GT frequency sysfs setup to throttle reporting implementation.

## Risks
Callers of `get_limit_reasons` cause runtime PM guarded MMIO reads, so they must tolerate hardware access errors only as represented by zero/masked register values.

## Test/build signals
Build with sysfs throttle users; runtime sysfs reads should match raw register reason bits after masking.
