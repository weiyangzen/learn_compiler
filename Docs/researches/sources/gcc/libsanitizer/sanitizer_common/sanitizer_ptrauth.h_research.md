# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_ptrauth.h

## Purpose
This header normalizes pointer-authentication handling for program counters, especially on AArch64 targets where return addresses may carry PAC bits. It lets stack-unwinding code strip authentication metadata without depending on a specific SDK.

## Important APIs/Data Structures
The key API is the `STRIP_PAC_PC(pc)` macro, which wraps `ptrauth_strip`. The header also supplies fallback definitions for `ptrauth_strip`, `ptrauth_auth_data`, and `ptrauth_string_discriminator` when native intrinsics are unavailable.

## Control Flow
There is no runtime control flow beyond macro expansion. At compile time, the header chooses among real `<ptrauth.h>` intrinsics, an inline-assembly `xpaclri` path for non-Apple AArch64 branch-protection builds, or identity fallbacks on all other targets.

## Dependencies
It depends on compiler feature detection such as `__has_feature(ptrauth_intrinsics)` and architecture macros like `__ARM_FEATURE_PAC_DEFAULT`. The inline assembly path assumes access to AArch64 register `x30`.

## Integration Points
`sanitizer_stacktrace.cpp` uses `STRIP_PAC_PC` when computing next PCs and walking frame chains. That keeps unwinding and symbolization stable on PAC-enabled binaries.

## Risks
The non-Apple fallback uses inline assembly that temporarily clobbers `x30`, so it is tightly coupled to AArch64 calling conventions. On unsupported toolchains the macros degrade to identity functions, which may leave PAC bits in addresses and reduce unwind quality.

## Test/Build Signals
This file is header-only and validated by whether PAC-enabled builds compile and produce sane backtraces. A failure mode is incorrect symbolization or bogus PCs on arm64e/branch-protection targets.
