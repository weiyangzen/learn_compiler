# Research: sources/llvm-project/libc/src/regex/regexec.h

## Purpose
This header declares or supports `regexec` inside LLVM libc, giving implementation files a private namespaced declaration that matches the public ABI contract.

## Important APIs/Data Structures
- Primary symbols: `regexec`.
- Key data structures are `regex_t`, `regmatch_t`, POSIX `REG_*` codes, and the implementation-private `regex_t.__internal` pattern pointer used by the current stub implementation.
- Direct includes: `hdr/types/regex_t.h`, `hdr/types/regmatch_t.h`, `hdr/types/size_t.h`, `src/__support/macros/config.h`.

## Control Flow
- This header has no runtime path; compile-time flow is include-guard entry, dependency inclusion, namespace entry, function declaration, and include-guard exit.

## Dependencies
- Regex files depend on POSIX regex macros/types plus LLVM libc allocation, string, and memory utilities; the current files do not depend on a full regex compiler/runtime.
- Direct include surface: `hdr/types/regex_t.h`, `hdr/types/regmatch_t.h`, `hdr/types/size_t.h`, `src/__support/macros/config.h`.

## Integration Points
- Included by the corresponding source file and entrypoint declarations so `regexec` remains aligned with LLVM libc namespace and public header wiring.

## Risks
- Prototype, include-guard, or namespace drift can break the link between public ABI declarations and private implementation files.
- Regex support is currently stub-like; callers may expect POSIX pattern syntax, capture counts, and matching semantics that are not implemented yet.

## Test/Build Signals
- Build should compile and link the matching LLVM libc entrypoint/header target for regexec.
- Tests should document current stub limits, successful literal/simple behavior, no-match returns, error-message sizing/copying, allocation failure, and cleanup through `regfree`.
