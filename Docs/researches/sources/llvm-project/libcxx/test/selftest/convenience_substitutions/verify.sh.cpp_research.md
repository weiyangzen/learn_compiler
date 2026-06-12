# Research: sources/llvm-project/libcxx/test/selftest/convenience_substitutions/verify.sh.cpp

## Purpose

This source file covers libc++ lit self-test for convenience substitutions; its practical goal is to ensure convenience substitutions expand to the intended build/run/verify commands.

## Important APIs/Data Structures

The central APIs and fixtures are %{build}, %{run}, and %{verify}. Local declarations detected in the file include `Foo`. The file uses 0 compile-time assertion(s), 0 runtime assertion(s), and 1 verify diagnostic marker(s).

## Control Flow

Lit executes the explicit RUN lines in this file, so the main control path is command-substitution validation rather than C++ runtime behavior. Local fixtures such as `Foo` drive the edge cases.

## Dependencies

Direct includes are not used; the file relies on lit/Python configuration rather than C++ includes. Lit metadata present in the file includes `REQUIRES: verify-support`; `RUN: %{verify}`.

## Integration Points

The file validates the libc++ lit test harness itself rather than a library header; it integrates with suffix handling, substitutions, and feature discovery.

## Risks

Diagnostic wording and availability can vary by compiler, so the expected-error and expected-warning annotations must stay synchronized with Clang verify behavior.

## Test/Build Signals

Relevant lit gates are `REQUIRES: verify-support`. Passing signal is a successful verify run with all 1 expected diagnostic marker(s) matched and no unexpected diagnostics.
