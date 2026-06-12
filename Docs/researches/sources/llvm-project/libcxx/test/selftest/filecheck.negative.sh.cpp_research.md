# Research: sources/llvm-project/libcxx/test/selftest/filecheck.negative.sh.cpp

## Purpose
Validates FileCheck integration for libc++ shell tests by proving failed checks are observed through `not`.

## Important APIs/Data Structures
- Uses `REQUIRES: has-filecheck`, `FileCheck %s`, `CHECK:` lines, shell pipes, and `not` for the negative variant.

## Control Flow
- The RUN command pipes `hello world` to FileCheck; the normal test expects a match, while the negative test expects FileCheck to fail because the pattern is intentionally absent.

## Dependencies
- Depends on libc++ lit substitutions, the configured compiler/linker/executor, and any tools/features named by directives.

## Integration Points
- Protects the common LLVM FileCheck testing pattern in libc++ tests.

## Risks
- Misdetected `has-filecheck`, broken pipe handling, or incorrect `not` behavior can invert the signal.

## Test/Build Signals
- Observed lit directives: REQUIRES: has-filecheck | RUN: echo "hello world" | not FileCheck %s | CHECK: foobar.
- Passing or expected-failing lit status is the primary build signal for this selftest.
