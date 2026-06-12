# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_rps.h

## Purpose
`intel_rps.h` declares the public RPS interface for GT power management, frequency controls, wait boosting, debug dumping, IRQ handling, and display/IPS integration.

## Important APIs/data structures
- Frequency units: `GT_FREQUENCY_MULTIPLIER` and `GEN9_FREQ_SCALER` describe common conversions.
- Lifecycle declarations include init, sanitize, register/unregister, enable/disable, park/unpark.
- Control declarations include boost handling, min/max/boost frequency accessors, threshold accessors, raw frequency cap readers, unslice raise/lower, and throttle/MMIO helpers.
- Inline flag helpers manage `INTEL_RPS_ENABLED`, `INTEL_RPS_ACTIVE`, `INTEL_RPS_INTERRUPTS`, and `INTEL_RPS_TIMER`.
- `i915_display_rps_interface` exports callbacks for display-facing RPS operations.

## Control flow
The header itself only declares functions and inline bit operations. Higher-level GT code uses lifecycle calls during driver/GT bring-up and power transitions. IRQ code calls `gen5_rps_irq_handler()`, `gen6_rps_irq_handler()`, or `gen11_rps_irq_handler()`. Sysfs/debug paths call the getters/setters and dump helper.

## Dependencies
It includes `intel_rps_types.h` and `i915_reg_defs.h`, and forward declares `struct i915_request` and `struct drm_printer`. The inlines use Linux bitops against `rps->flags`.

## Integration points
This header is the contract between RPS implementation and callers in GT PM, interrupt handling, request wait paths, display code, sysfs/debugfs, and GuC SLPC-aware paths. The flag helpers let other code test whether RPS is enabled, active, interrupt-driven, or timer-driven without knowing bit positions.

## Risks
The API mixes raw hardware opcodes and MHz-facing values; callers must choose the correct function. Several functions are no-ops or delegated when GuC SLPC owns frequency control, so assumptions about local `struct intel_rps` state can be wrong on newer platforms.

## Test/build signals
No direct selftest is included in the header. Build coverage comes from consumers of the RPS API, while implementation selftests are included from `intel_rps.c`.
