# Research: sources/llvm-project/libc/src/regex/CMakeLists.txt

## Purpose
This CMake file defines build targets and dependency edges for the regex subset so LLVM libc can compile the listed entrypoints and helper libraries in the right platform configuration.

## Important APIs/Data Structures
- Primary symbols: `regcomp`, `regerror`, `regexec`, `regfree`.
- Key data structures are `regex_t`, `regmatch_t`, POSIX `REG_*` codes, and the implementation-private `regex_t.__internal` pattern pointer used by the current stub implementation.

## Control Flow
- CMake reads the target declarations, associates sources and headers with entrypoint/helper libraries, and exposes dependencies to parent libc build files.

## Dependencies
- Regex files depend on POSIX regex macros/types plus LLVM libc allocation, string, and memory utilities; the current files do not depend on a full regex compiler/runtime.

## Integration Points
- Integrated by parent LLVM libc CMake files, which consume these targets when assembling libc entrypoint object libraries and platform-specific builds.

## Risks
- Regex support is currently stub-like; callers may expect POSIX pattern syntax, capture counts, and matching semantics that are not implemented yet.

## Test/Build Signals
- Build should compile the CMake targets declared here and resolve all listed dependencies.
- Tests should document current stub limits, successful literal/simple behavior, no-match returns, error-message sizing/copying, allocation failure, and cleanup through `regfree`.
