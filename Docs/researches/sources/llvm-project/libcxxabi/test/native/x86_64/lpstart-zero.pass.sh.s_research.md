# Research: sources/llvm-project/libcxxabi/test/native/x86_64/lpstart-zero.pass.sh.s

## Purpose
Checks x86_64 unwinder/personality handling when LSDA landing-pad start encoding is zero.

## Important APIs/Data Structures
Uses hand-written x86_64 assembly, CFI/unwind metadata, and lit shell commands to produce an executable with a crafted LSDA.

## Control Flow
The assembly path raises/handles an exception using the crafted metadata; successful execution validates that a zero lpstart is accepted as intended.

## Dependencies
Part of the listed libcxxabi test slice and integrated through LLVM lit naming conventions such as `.pass.cpp`, `.compile.pass.cpp`, or `.pass.sh.s`.

## Integration Points
For libcxxabi, this file connects to the ABI test suite through lit discovery and to runtime/compiler ABI entry points through its includes and test scenario.

## Risks
LSDA edge cases are metadata-level ABI details that normal compiler output may not cover. Incorrect interpretation can misroute landing pads.

## Test/Build Signals
`.pass.sh.s` native assembly test; failures appear as assembly/link errors, unwind aborts, or abnormal exit.
