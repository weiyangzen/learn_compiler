# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_rps_types.h

## Purpose
`intel_rps_types.h` defines the state containers used by the RPS implementation, including IPS power accounting, manual residency sampling, flags, frequency caps, and the main `struct intel_rps`.

## Important APIs/data structures
- `struct intel_ips` stores Gen5 IPS counters, time stamps, power estimates, correction factor, and chipset power constants.
- `struct intel_rps_ei` stores elapsed-interval samples for VLV/CHV manual residency calculations.
- The anonymous enum defines bit positions for RPS enabled/active/interrupt/timer state.
- `struct intel_rps_freq_caps` carries hardware RP0/RP1/RPn capabilities in raw units.
- `struct intel_rps` contains locks, timer/work, PM interrupt state, frequency limits, power threshold state, waiter/boost counters, and IPS/EI samples.

## Control flow
This file has no executable flow. The fields are initialized by `intel_rps_init_early()` and `intel_rps_init()`, then updated by enable/park/unpark, IRQ handlers, workqueue callbacks, timer callbacks, sysfs setters, and IPS exports.

## Dependencies
It includes Linux atomic, ktime, mutex, type, and workqueue definitions. The full container relationship is established in `intel_rps.c`, where `struct intel_rps` is recovered from `struct intel_gt`.

## Integration points
The `struct intel_rps` instance lives in `struct intel_gt`. Its nested `power` state feeds dynamic threshold programming, `num_waiters` feeds request wait boosting, and `ips` fields are shared with the external `intel_ips` interface.

## Risks
Different fields have different locking domains: `lock` protects enabling and worker frequency changes, `power.mutex` protects threshold mode, `gt->irq_lock` protects work/PM IRQ state, and `mchdev_lock` protects IPS data. Frequency fields are raw platform opcodes, not necessarily MHz. Atomic active and pin-like counters are relied on by asynchronous timer/work/IRQ code.

## Test/build signals
The type header has no tests. Any structural change is validated through compilation of `intel_rps.c`, GuC SLPC integration, debug/sysfs users, and RPS selftests included from the implementation.
