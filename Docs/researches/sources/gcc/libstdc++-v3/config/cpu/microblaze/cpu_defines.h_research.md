# Research: sources/gcc/libstdc++-v3/config/cpu/microblaze/cpu_defines.h

## Purpose
Adds MicroBlaze-specific compile-time policy, currently disabling verbose terminate support.

## Important APIs/Data Structures
Defines `_GLIBCXX_NO_VERBOSE_TERMINATE` alongside the include guard.

## Control Flow
There is no runtime behavior; the macro is consumed by other libstdc++ sources during compilation.

## Dependencies
Depends on downstream runtime/exception code checking `_GLIBCXX_NO_VERBOSE_TERMINATE` before enabling detailed terminate diagnostics.

## Integration Points
Selected for MicroBlaze builds to tailor exception-handling behavior and binary footprint/feature tradeoffs.

## Risks
This is policy, not mechanism. The main risk is feature drift: if MicroBlaze support improves and this macro remains, the target may keep unnecessarily degraded diagnostics.

## Test/Build Signals
Build signal: MicroBlaze-only header selection. Test signal: exception/terminate behavior tests on MicroBlaze builds would show whether verbose termination is intentionally absent.
