# Research: sources/llvm-project/libcxxabi/test/exception_object_alignment.2.pass.cpp

## Purpose
Checks that generated exception-object initialization does not assume stronger alignment than the runtime allocation ABI guarantees.

## Important APIs/Data Structures
Uses a small `exception` type with a constructor and derived `foo`, then throws/catches it to exercise compiler-emitted exception storage setup.

## Control Flow
`main` throws `foo` and catches through the exception path; the important signal is that construction and catch handling complete without an alignment-sensitive crash.

## Dependencies
Lit annotations: UNSUPPORTED: no-exceptions. Part of the listed libcxxabi test slice and integrated through LLVM lit naming conventions such as `.pass.cpp`, `.compile.pass.cpp`, or `.pass.sh.s`.

## Integration Points
For libcxxabi, this file connects to the ABI test suite through lit discovery and to runtime/compiler ABI entry points through its includes and test scenario.

## Risks
Targets with older Darwin exception alignment are the motivating case; over-aligned memset or copy emission can pass on common machines while failing on deployment runtimes.

## Test/Build Signals
Marked `UNSUPPORTED: no-exceptions`; lit success is compile, link, and run without a segmentation fault.
