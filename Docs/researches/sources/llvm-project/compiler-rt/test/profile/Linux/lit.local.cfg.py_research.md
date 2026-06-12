# Research: sources/llvm-project/compiler-rt/test/profile/Linux/lit.local.cfg.py

## Purpose
Configures lit behavior for this platform-specific profile test directory, including feature checks, suffixes, and unsupported-target filtering used by the surrounding tests.

## Important APIs and data structures
Test symbols include `getRoot`. Runtime/library APIs referenced include `read`, `wait`.

## Control flow
Because this is an input/helper, control starts when another test compiles or loads it; local execution is driven by its exported functions and `main` if linked as a program. Runtime entry is through helper symbols rather than a conventional `main` in this file; the functions are linked or inspected by surrounding commands.

## Dependencies
Platform/tooling dependencies called out by the file include gold, Linux runtime.

## Integration points
The file integrates with the compiler-rt profile lit suite as a standalone test or platform-specific test case.

## Risks
The main risk is drift between compiler instrumentation output and the checked lit/FileCheck expectations.

## Test/build signals
Build/test signals are indirect: the file succeeds when the driver tests that include it can compile/link/load it and their FileCheck expectations still match.
