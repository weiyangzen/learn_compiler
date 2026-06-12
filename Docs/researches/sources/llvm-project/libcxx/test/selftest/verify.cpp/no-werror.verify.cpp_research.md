# Research: sources/llvm-project/libcxx/test/selftest/verify.cpp/no-werror.verify.cpp

## Purpose
Validates clang-verify diagnostics handling for libc++ `.verify.cpp` tests, including correct diagnostics, wrong diagnostics, warnings, and explicit no-diagnostic markup.

## Important APIs/Data Structures
- Uses `expected-error`, `expected-warning`, or `expected-no-diagnostics` comments plus simple code that either compiles cleanly or triggers `Foo::x` lookup failure / unused-variable warning.
- Local helper names detected: f.

## Control Flow
- The verify test format compiles with diagnostic matching enabled and compares emitted diagnostics against inline expectations; some files are XFAIL to prove mismatches are caught.

## Dependencies
- Depends on libc++ lit substitutions, the configured compiler/linker/executor, and any tools/features named by directives.

## Integration Points
- Protects compile-time diagnostic tests throughout libc++ from broken verify wiring or warning-policy confusion.

## Risks
- Compiler diagnostic wording changes, Werror interaction, or missing no-diagnostic markup can change expected status.

## Test/Build Signals
- Observed lit directives: ADDITIONAL_COMPILE_FLAGS: -Wunused-variable.
- Passing or expected-failing lit status is the primary build signal for this selftest.
