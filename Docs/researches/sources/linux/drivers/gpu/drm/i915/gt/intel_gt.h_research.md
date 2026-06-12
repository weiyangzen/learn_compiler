# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt.h

## Purpose
This header declares the public GT core interface used by the rest of i915. It defines GT IP/stepping predicates, GT tracing, container helpers between GT and uc/GSC objects, lifecycle entry points, iteration macros, fault/reset helpers, scratch access, mapping policy, and bind-context readiness APIs.

## Important APIs/data structures
Important macros include `IS_GFX_GT_IP_RANGE`, `IS_MEDIA_GT_IP_RANGE`, `IS_GFX_GT_IP_STEP`, `IS_MEDIA_GT_IP_STEP`, `GT_TRACE`, `for_each_gt`, `for_each_engine`, and `for_each_engine_masked`. Public functions mirror the lifecycle implemented in `intel_gt.c`, including init/probe/register/remove/release, fault clearing, idle waiting, information printing, coherent mapping, and bind context state.

## Control flow
This file has no runtime control flow beyond inline helpers. It centralizes compile-time and inline checks that callers use before entering platform-specific branches. Iterator macros drive engine and GT traversal in implementation files such as PM, requests, IRQ, and core init.

## Dependencies
It includes `intel_engine_types.h`, `intel_gt_types.h`, and `intel_reset.h`, and forward-declares i915 and printer types. Its inline functions assume the full `struct intel_gt` layout from `intel_gt_types.h`.

## Integration points
Almost every listed C file includes this header directly or indirectly. It provides the common ABI for GT lifecycle coordination, workarounds, engine iteration, and conversion between nested firmware structures and their owning GT.

## Risks
The IP/step macros contain build-time assumptions and are intended for specific GT types; using media checks on non-standalone media platforms or graphics checks against media GTs would misclassify hardware. The engine iterator macros assume `gt->info.engine_mask` and `gt->engine[]` are already initialized.

## Test/build signals
Compile failures expose signature drift against implementations. Runtime validation comes indirectly through all GT init, PM, IRQ, and sysfs/debugfs users that depend on these declarations and iterator semantics.
