# Research: sources/linux/drivers/gpu/drm/xe/compat-i915-headers/intel_uncore.h

## Purpose
This compatibility header implements a minimal i915-style uncore interface on top of Xe MMIO helpers so shared display code can perform register reads, writes, masked updates, and forcewake-aware access.

## Important APIs/data structures
- Inline functions include `intel_uncore_read()`, `intel_uncore_read8()`, `intel_uncore_read16()`, `intel_uncore_write()`, `intel_uncore_write8()`, `intel_uncore_posting_read()`, `intel_uncore_rmw()`, `intel_uncore_read_fw()`, `intel_uncore_write_fw()`, `intel_uncore_read_notrace()`, and `intel_uncore_write_notrace()`.
- Helpers convert i915 register objects to `struct xe_reg` through `i915_mmio_reg_offset()` and `XE_REG()`.
- The compatibility `intel_uncore` object is expected to be embedded in `struct xe_device`.

## Control flow
Each inline helper obtains the owning `xe_device`, converts the i915 register offset to a Xe register, then calls the matching `xe_mmio_*` function on the root tile MMIO object. Read-modify-write helpers read, mask, and write in place.

## Dependencies
The header includes `i915_reg_defs.h`, `xe_device.h`, `xe_device_types.h`, and `xe_mmio.h`. It depends on Xe root-tile MMIO accessors and on i915 register-offset helper compatibility.

## Integration points
This is the main bridge between shared Intel display code and Xe's MMIO layer. Display initialization, power management, interrupt, and register programming code can use i915 uncore call sites while executing against Xe device state.

## Risks
Most helpers target the root tile, so users must not assume tile-specific register routing unless explicitly handled elsewhere. Forcewake variants are thin aliases, so callers that rely on i915 forcewake side effects must be audited. Width-specific accessors must match register definitions.

## Test/build signals
Build signals are shared display code compiling without i915's full uncore implementation. Runtime signals are correct display register programming, no MMIO access faults, and matching behavior for traced, notrace, and forcewake-style paths.
