# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_llc.c

## Purpose
This file verifies the LLC/ring-frequency programming table used on Gen6-style platforms. It compares the expected IA and ring frequencies computed by i915 against values read back from the PCODE min-frequency table.

## Important APIs/data structures
- `st_llc_verify()` is the public selftest hook declared in `selftest_llc.h`.
- `gen6_verify_ring_freq()` performs the actual table walk.
- `struct intel_llc`, `struct ia_constants`, and `struct intel_rps` provide LLC state, IA/Ring scaling constants, and GPU-frequency conversion.
- Hardware access flows through `get_ia_constants()`, `calc_ia_freq()`, `snb_pcode_read()`, and `intel_gpu_freq()`.

## Control flow
`st_llc_verify()` delegates to `gen6_verify_ring_freq()`. The helper takes a runtime-PM wakeref, fetches IA constants, iterates every GPU frequency from `min_gpu_freq` to `max_gpu_freq`, computes expected IA and ring frequencies, reads `GEN6_PCODE_READ_MIN_FREQ_TABLE`, and compares the two encoded byte fields against expectations. It releases the wakeref on all exits.

## Dependencies
- i915 LLC, RPS, uncore, runtime PM, and Sandy Bridge PCODE accessors.
- Platform graphics version affects the frequency scaling passed to `intel_gpu_freq()`.

## Integration points
- Used by LLC/RPS selftest wiring to catch mismatches between software-calculated frequency tables and firmware-visible PCODE state.
- Integrates with GT uncore runtime PM because PCODE reads require the device to be awake.

## Risks
- PCODE access failure returns `-ENXIO`; platform or firmware quirks can make this test hardware-dependent.
- Frequency scaling differs on Gen9+, so the diagnostic MHz conversion must track generation rules.
- The test assumes `get_ia_constants()` can describe the whole table; if constants are unavailable it silently skips after taking PM.

## Test/build signals
- Build signal: `selftest_llc.c` must compile with `intel_rps.h` and the LLC helper declarations.
- Runtime success is `st_llc_verify()` returning zero with no mismatch logs for CPU or ring frequency fields.
