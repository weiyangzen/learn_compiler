# Research: sources/llvm-project/libcxxabi/test/native/arm-linux-eabi/ttype-encoding-90.pass.sh.s

## Purpose
Native ARM EHABI assembly test for type-table encoding variant `0x90` in exception handling metadata.

## Important APIs/Data Structures
Contains hand-written ARM assembly and exception table records selected to exercise the nonzero type encoding path.

## Control Flow
lit assembles and links the source, then runs it so the unwinder and libc++abi personality routines consume the encoded type table.

## Dependencies
Part of the listed libcxxabi test slice and integrated through LLVM lit naming conventions such as `.pass.cpp`, `.compile.pass.cpp`, or `.pass.sh.s`.

## Integration Points
For libcxxabi, this file connects to the ABI test suite through lit discovery and to runtime/compiler ABI entry points through its includes and test scenario.

## Risks
Encoding-specific regressions can be invisible in C++ tests because compilers may not generate this exact table form.

## Test/Build Signals
Runs only where the ARM local config allows native execution; pass means the encoded type table was interpreted correctly.
