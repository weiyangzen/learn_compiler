# Research: sources/llvm-project/compiler-rt/test/profile/Posix/lit.local.cfg.py

## Purpose
Configures lit behavior for this platform-specific profile test directory, including feature checks, suffixes, and unsupported-target filtering used by the surrounding tests.

## Important APIs and data structures
The file is intentionally small and uses compiler/lit substitutions as the primary API surface rather than declaring local data structures.

## Control flow
Because this is an input/helper, control starts when another test compiles or loads it; local execution is driven by its exported functions and `main` if linked as a program.

## Dependencies
Platform/tooling dependencies called out by the file include Windows runtime, POSIX runtime.

## Integration points
The file integrates with the compiler-rt profile lit suite as a standalone test or platform-specific test case.

## Risks
The main risk is drift between compiler instrumentation output and the checked lit/FileCheck expectations.

## Test/build signals
Build/test signals are indirect: the file succeeds when the driver tests that include it can compile/link/load it and their FileCheck expectations still match.
