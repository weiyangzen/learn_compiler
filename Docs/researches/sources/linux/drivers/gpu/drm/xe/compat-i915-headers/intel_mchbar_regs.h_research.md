# Research: sources/linux/drivers/gpu/drm/xe/compat-i915-headers/intel_mchbar_regs.h

## Purpose
This compatibility header re-exports i915 MCHBAR register definitions for Xe display code that still uses i915 include names.

## Important APIs/data structures
- It includes `../../i915/intel_mchbar_regs.h`.
- No additional macros or types are defined locally.

## Control flow
There is no executable control flow.

## Dependencies
It depends on the i915 MCHBAR register header and its transitive type requirements.

## Integration points
Display memory-controller or bandwidth code compiled under Xe can resolve existing i915 MCHBAR register references through this shim.

## Risks
The file provides no abstraction boundary beyond include redirection, so i915 register definition changes propagate directly into Xe builds.

## Test/build signals
Successful compilation of Xe display code using MCHBAR definitions is the build signal. Runtime validation belongs to the MMIO users that read those registers.
