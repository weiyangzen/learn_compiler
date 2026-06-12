# Research: sources/gcc/libsanitizer/include/system/asm/ptrace.h

## Purpose
This wrapper patches missing ARM `ptrace` VFP register-size definitions in older system headers. Its role is compatibility, not new functionality.

## Important APIs/data structures
- `#include_next <asm/ptrace.h>` forwards to the platform header first.
- If `__arm__` is set and `ARM_VFPREGS_SIZE` is absent, it defines `ARM_VFPREGS_SIZE` as the user-visible VFP register block size.
- There are no functions or structs; the exported surface is one macro definition.

## Control flow
All control flow is preprocessor-driven: include the real header, then conditionally add the missing constant for old ARM kernels/header sets.

## Dependencies
It depends entirely on the platform’s native `<asm/ptrace.h>` and on architecture detection via `__arm__`.

## Integration points
This file integrates into libsanitizer builds that need consistent `ptrace`-related constants across kernel-header versions. It is particularly relevant for crash handling or register inspection code elsewhere in sanitizer runtimes.

## Risks
Compatibility shims like this can drift if upstream kernel definitions change shape or semantics. The fallback constant also assumes the older missing definition matches the hard-coded size.

## Test/build signals
There is no runtime path to test here; the signal is build-time portability. The comments document the kernel vintage that motivated the shim, which is the main maintenance clue.
