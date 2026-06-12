# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_getauxval.h

## Purpose
`sanitizer_getauxval.h` centralizes availability and compatibility handling for `getauxval`. Sanitizer code can use it without duplicating glibc, Android, Fuchsia, and NetBSD conditions.

## Important APIs/Data Structures
The main exported macro is `SANITIZER_USE_GETAUXVAL`. On Linux/Fuchsia with supported libc/API conditions it includes `<sys/auxv.h>`. Otherwise it declares a weak `getauxval`. On NetBSD it defines an inline `getauxval` that scans `_dlauxinfo()` entries.

## Control Flow
Compile-time branches choose the strategy. The NetBSD inline implementation loops through `AuxInfo` entries until `AT_NULL` and returns the matched value or `0`.

## Dependencies
The header includes `sanitizer_platform.h` and `sanitizer_glibc_version.h`. NetBSD additionally includes `<dlfcn.h>` and `<elf.h>`.

## Integration Points
Platform code needing auxiliary vector values includes this header and checks `SANITIZER_USE_GETAUXVAL`. Weak declaration support lets runtimes built against older Android levels probe newer devices at runtime.

## Risks
Weak `getauxval` use depends on platform linker semantics. Returning `0` for missing NetBSD entries can be ambiguous when a real value is zero. The feature macro must stay in sync with libc/API availability.

## Test/Build Signals
Build matrix coverage should include old glibc, Android API levels, Fuchsia, and NetBSD. Runtime tests should check missing and present auxiliary values and weak-symbol behavior.
