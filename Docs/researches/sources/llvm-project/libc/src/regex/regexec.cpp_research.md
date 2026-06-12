# Research: sources/llvm-project/libc/src/regex/regexec.cpp

## Purpose
This source implements `regexec` in the current LLVM libc regex layer; the implementation is intentionally limited and shares `regex_t.__internal` storage with the other regex files.

## Important APIs/Data Structures
- Primary symbols: `regexec`.
- Key data structures are `regex_t`, `regmatch_t`, POSIX `REG_*` codes, and the implementation-private `regex_t.__internal` pattern pointer used by the current stub implementation.
- Direct includes: `src/regex/regexec.h`, `hdr/regex_macros.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/string/memory_utils/inline_strstr.h`.

## Control Flow
- `regexec` reads the stored pattern from `regex_t.__internal`, applies the current stub matching rules, and returns success or `REG_NOMATCH` without a full regex VM.

## Dependencies
- Regex files depend on POSIX regex macros/types plus LLVM libc allocation, string, and memory utilities; the current files do not depend on a full regex compiler/runtime.
- Direct include surface: `src/regex/regexec.h`, `hdr/regex_macros.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/string/memory_utils/inline_strstr.h`.

## Integration Points
- Integrated as part of the LLVM libc regex subsystem; public callers reach `regexec` through libc ABI headers while this source connects to internal support code.

## Risks
- Regex support is currently stub-like; callers may expect POSIX pattern syntax, capture counts, and matching semantics that are not implemented yet.
- Visible TODO/stub notes mark incomplete behavior that should be tracked in tests and documentation.

## Test/Build Signals
- Build should compile and link the matching LLVM libc entrypoint/header target for regexec.
- Tests should document current stub limits, successful literal/simple behavior, no-match returns, error-message sizing/copying, allocation failure, and cleanup through `regfree`.
