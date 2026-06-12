# Research: sources/linux/drivers/gpu/drm/xe/compat-i915-headers/intel_clock_gating.h

## Purpose
This header forwards i915 clock-gating declarations to Xe display compatibility code.

## Important APIs/data structures
- It includes `../../i915/intel_clock_gating.h`.
- No Xe-local APIs are added.

## Control flow
There is no control flow. The preprocessor makes i915 clock-gating declarations visible to code compiled in the Xe tree.

## Dependencies
It depends on the i915 display support header and any types that header requires.

## Integration points
Xe display code that is shared with or adapted from i915 can include this compatibility path without changing include names.

## Risks
This pass-through makes Xe sensitive to i915 declaration changes. If Xe does not implement a required hook behind a newly exposed declaration, build failures or stub mismatches can occur.

## Test/build signals
The relevant signal is a successful Xe display build with shared Intel display sources. There is no independent runtime behavior in this header.
