# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvmlibc/RestrictSystemLibcHeadersCheck.h

## Purpose
Declares the LLVM libc restricted system libc header check.

## Important APIs/Data Structures
`RestrictSystemLibcHeadersCheck` derives from `portability::RestrictSystemIncludesCheck`, passes `-*` to the base constructor, and overrides `registerPPCallbacks`.

## Control Flow
The class delegates most behavior to the portability check while customizing preprocessor callback creation to allow compiler-provided headers.

## Dependencies
Depends on `../ClangTidyCheck.h` and `../portability/RestrictSystemIncludesCheck.h`.

## Integration Points
Registered by the llvmlibc module as `llvmlibc-restrict-system-libc-headers`.

## Risks
Because it subclasses a portability check, upstream changes to base callback behavior can affect diagnostics here. The constructor's default restriction string is part of policy.

## Test/Build Signals
Build signal is compilation with the portability module linked. Tests should verify the override callback, not just base-class behavior.
