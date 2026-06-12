# Research: sources/llvm-project/libc/src/regex/regcomp.cpp

## Purpose
This source implements `regcomp` in the current LLVM libc regex layer; the implementation is intentionally limited and shares `regex_t.__internal` storage with the other regex files.

## Important APIs/Data Structures
- Primary symbols: `regcomp`.
- Key data structures are `regex_t`, `regmatch_t`, POSIX `REG_*` codes, and the implementation-private `regex_t.__internal` pattern pointer used by the current stub implementation.
- Direct includes: `src/regex/regcomp.h`, `hdr/regex_macros.h`, `src/__support/CPP/new.h`, `src/__support/CPP/string_view.h`, `src/__support/alloc-checker.h`, `src/__support/macros/config.h`, `src/string/memory_utils/inline_memcpy.h`.

## Control Flow
- `regcomp` allocates a copy of the pattern, stores it in `regex_t.__internal`, sets `re_nsub` to zero, and reports allocation failure as `REG_ESPACE`.

## Dependencies
- Regex files depend on POSIX regex macros/types plus LLVM libc allocation, string, and memory utilities; the current files do not depend on a full regex compiler/runtime.
- Direct include surface: `src/regex/regcomp.h`, `hdr/regex_macros.h`, `src/__support/CPP/new.h`, `src/__support/CPP/string_view.h`, `src/__support/alloc-checker.h`, `src/__support/macros/config.h`, `src/string/memory_utils/inline_memcpy.h`.

## Integration Points
- Integrated as part of the LLVM libc regex subsystem; public callers reach `regcomp` through libc ABI headers while this source connects to internal support code.

## Risks
- Regex support is currently stub-like; callers may expect POSIX pattern syntax, capture counts, and matching semantics that are not implemented yet.
- Visible TODO/stub notes mark incomplete behavior that should be tracked in tests and documentation.
- Manual allocation or mapping requires precise cleanup on every success and failure path.

## Test/Build Signals
- Build should compile and link the matching LLVM libc entrypoint/header target for regcomp.
- Tests should document current stub limits, successful literal/simple behavior, no-match returns, error-message sizing/copying, allocation failure, and cleanup through `regfree`.
