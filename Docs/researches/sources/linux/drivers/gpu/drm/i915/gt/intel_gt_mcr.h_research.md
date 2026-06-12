# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_mcr.h

## Purpose
This header exposes the GT MCR register API and iteration support for steering through subslices/DSS instances.

## Important APIs/data structures
It declares MCR init, lock, unlock, sanitize, specific-instance reads, read-any variants, unicast/multicast writes, multicast RMW, steering lookup/reporting, DSS steering lookup, and MCR wait helper. It also defines `_HAS_SS` and `for_each_ss_steering`.

## Control flow
The macros iterate possible subslice/DSS IDs, translate each to steering group/instance, and filter to present subslices using either topology-based or Xe_HP DSS lookup rules.

## Dependencies
It includes `intel_gt_types.h`, which provides `struct intel_gt`, steering enums, SSEU info, and register types.

## Integration points
Workaround code, register access code, debugfs, and fault handling include this header when operating on MCR registers.

## Risks
Callers must observe lock requirements documented by implementation functions, especially for `_fw` variants. The iteration macro assumes `gt->info.sseu` has been initialized.

## Test/build signals
Compile coverage catches API drift. Runtime signals include correct per-subslice programming and no lockdep violations in MCR call paths.
