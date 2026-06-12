# Research: sources/llvm-project/bolt/test/runtime/AArch64/Inputs/basic-instrumentation.s

## Purpose
This AArch64 assembly fixture is a minimal program input for runtime instrumentation tests.

## Important APIs and Data Structures
It defines only `main`, which returns zero. There are no embedded RUN lines because this file is consumed by tests in a parent directory.

## Control Flow
The control flow is a single entry to `main` followed by a return, giving parent tests a stable function to instrument.

## Dependencies
It depends on AArch64 assembly syntax and the parent test's compile/link commands.

## Integration Points
It integrates with BOLT runtime instrumentation tests as a small target binary.

## Risks
Changing the symbol name or return sequence can break parent FileCheck expectations or profile checks.

## Test/Build Signals
Signals come from parent tests successfully assembling, instrumenting, running, and reading generated fdata.
