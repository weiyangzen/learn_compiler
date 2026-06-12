# Research: sources/linux/drivers/gpu/drm/i915/i915_reg_defs.h

## Purpose
`i915_reg_defs.h` provides the typed building blocks used by i915 register definition headers. It wraps raw MMIO offsets in small structs so register APIs can distinguish normal MMIO registers from multicast/multicast-register variants while still sharing offset helpers.

## Important APIs/data structures
The key data structures are `i915_reg_t`, `i915_mcr_reg_t`, `struct i915_irq_regs`, and `struct i915_error_regs`. Macros include `_MMIO(r)`, `MCR_REG(offset)`, `INVALID_MMIO_REG`, `i915_mmio_reg_offset(r)`, `i915_mmio_reg_equal(a, b)`, `i915_mmio_reg_valid(r)`, `I915_IRQ_REGS()`, and `I915_ERROR_REGS()`.

## Control flow
There is no runtime control flow. `_Generic` dispatch in `i915_mmio_reg_offset()` resolves at compile time for supported register wrapper types. Aggregate initializer macros create typed constants for interrupt and error register triplets.

## Dependencies
The file includes `drm/intel/pick.h` and `drm/intel/reg_bits.h`, giving users access to Intel selection helpers and bit/field macros used by register headers.

## Integration points
`i915_reg.h` and related GT/display register headers use these wrappers. Driver MMIO accessors consume `i915_reg_t` or `i915_mcr_reg_t` values, while interrupt setup can pass around `struct i915_irq_regs` bundles.

## Risks
The generic offset helper only supports the declared wrapper types; adding new register wrapper classes requires updating it. Treating `INVALID_MMIO_REG` as a real register or bypassing typed wrappers weakens validation and can hide bad register programming.

## Test/build signals
Compilation is the primary signal: invalid wrapper types fail `_Generic` selection, and struct initializer misuse is caught at build time. Runtime validation comes indirectly through register programming paths that use these definitions.
