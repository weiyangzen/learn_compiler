# Research: sources/gcc/libgomp/config/linux/x86/spincount.h

## Purpose
Adjusts libgomp's default spin count on x86 hybrid CPUs to avoid excessive busy-waiting.

## Important APIs/Data Structures
- `do_adjust_default_spincount()` is the only API.
- On x86_64 it uses `__get_cpuid_count(7, 0, ...)` and updates global `gomp_spin_count_var`.

## Control Flow
- The function checks CPUID leaf `7.0` and inspects EDX bit 15 for the Hybrid feature.
- If present, it forces `gomp_spin_count_var = 1LL`.
- Non-x86_64 targets compile to an empty inline stub.

## Dependencies
- Includes `cpuid.h` and `libgomp.h` on x86_64.

## Integration Points
- Intended to run during runtime initialization where default spin heuristics are tuned per target.

## Risks
- Only hybrid detection is considered; other microarchitectural cases still use the generic default.
- Because the function mutates a global tuning knob, call order relative to environment overrides matters.

## Test/Build Signals
- Build signal is availability of `cpuid.h` and x86_64 builtins.
- Runtime signal is reduced spin count on Alder Lake style systems.
