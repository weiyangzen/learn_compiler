# Research: sources/gcc/libsanitizer/lsan/lsan_preinit.cpp

## Purpose
This file forces `__lsan_init` to run in the ELF preinit stage when supported. Its entire role is to make standalone LeakSanitizer initialize as early as possible, before ordinary constructors run.

## Important APIs/data structures
- The static `preinit` symbol is a function pointer placed in `.preinit_array`.
- The target of that pointer is `__lsan_init` from `lsan.h`.

## Control flow
There is no runtime branching beyond the compile-time guard. If `SANITIZER_CAN_USE_PREINIT_ARRAY` is true, the linker puts `preinit` into the binary’s preinit array and the loader calls `__lsan_init` during process startup.

## Dependencies
The file includes only `lsan.h`.

## Integration points
This is a link-time integration point rather than a normal function call path. It complements later initialization paths in interceptors and platform startup code by making the allocator/interceptor state available before most user code runs.

## Risks
Platforms without preinit-array support silently skip this mechanism, so startup behavior varies by target. Correctness also depends on the symbol making it into the main executable, as the comment notes.

## Test/build signals
`SANITIZER_CAN_USE_PREINIT_ARRAY` is the key build signal. This file is a good indicator that initialization-order regressions should be tested with globals and constructors, not just with code reached after `main()`.
