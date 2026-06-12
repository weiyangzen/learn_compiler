# Research: sources/linux/drivers/gpu/drm/xe/compat-i915-headers/i915_reg_defs.h

## Purpose
This compatibility header forwards i915 register definition helpers into the Xe display build.

## Important APIs/data structures
- It includes `../../i915/i915_reg_defs.h`.
- The forwarded definitions include i915 register types and offset helpers used by the Xe compatibility uncore layer.

## Control flow
There is no runtime logic; this is a pure include shim.

## Dependencies
It depends on the i915 header path and on the i915 register-definition ABI staying source-compatible with Xe display users.

## Integration points
`intel_uncore.h` and display code use i915-style register objects, then translate them to Xe register offsets for MMIO access.

## Risks
Because this file re-exports another subsystem's header, changes in i915 register helper semantics can affect Xe display compilation or behavior. The shim should remain narrow to make those dependencies visible.

## Test/build signals
Successful compilation of Xe display sources that use i915 register macros is the key signal. Runtime register access tests depend on the translation layer using the forwarded offsets correctly.
