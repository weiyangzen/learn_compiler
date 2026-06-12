# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_rps.h

## Purpose
This header declares the RPS live selftest functions used by i915 selftest registration code.

## Important APIs/data structures
- Declarations for `live_rps_control`, `live_rps_clock_interval`, `live_rps_frequency_cs`, `live_rps_frequency_srm`, `live_rps_power`, `live_rps_interrupt`, and `live_rps_dynamic`.
- Include guard: `SELFTEST_RPS_H`.

## Control flow
The header has no executable control flow. Each declared function accepts a generic `void *` argument that the implementation treats as a GT pointer.

## Dependencies
- No full type dependencies are required because the prototypes use `void *`.

## Integration points
- Included by `selftest_rps.c` and any test registration unit that lists RPS live tests.
- Keeps RPS test declarations separate from production RPS headers.

## Risks
- The untyped argument makes correct caller registration important; the compiler cannot verify the pointed-to type.
- Adding or removing RPS subtests requires synchronizing this header and implementation.

## Test/build signals
- Build signal: successful prototype matching with definitions in `selftest_rps.c` and consumers that register the live tests.
