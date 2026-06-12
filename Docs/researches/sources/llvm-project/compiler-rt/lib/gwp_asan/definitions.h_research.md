# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/definitions.h

## Purpose
This header centralizes low-level compiler attributes and branch prediction macros used by GWP-ASan's runtime code.

## Important APIs/Data Structures
It defines `GWP_ASAN_TLS_INITIAL_EXEC`, `GWP_ASAN_LIKELY`, `GWP_ASAN_UNLIKELY`, `GWP_ASAN_ALWAYS_INLINE`, and `GWP_ASAN_WEAK`. These are preprocessor macros rather than runtime data structures.

## Control Flow
There is no runtime control flow. The macros affect generated code by selecting TLS model, branch prediction metadata, forced inlining, and weak symbol linkage.

## Dependencies
The file has no include dependencies and assumes compiler support for GNU-style attributes and `__builtin_expect`.

## Integration Points
`guarded_pool_allocator_tls.h` uses the TLS macro for per-thread state. Hot allocator paths use likely/unlikely and always-inline macros. Android utility code uses weak symbol linkage for optional platform hooks.

## Risks
The macros are compiler-specific and may require portability work outside the supported toolchains. The initial-exec TLS model is a performance choice that can constrain dynamic loading environments.

## Test/Build Signals
Build success across supported compiler-rt targets is the main signal. Runtime tests indirectly exercise the TLS and inline-heavy allocator paths.
