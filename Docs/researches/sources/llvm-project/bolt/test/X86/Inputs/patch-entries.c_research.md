# Research: sources/llvm-project/bolt/test/X86/Inputs/patch-entries.c

## Purpose
This C fixture supports tests for patching function entries. It defines a small internal function and a `main` that calls it, giving BOLT a compact call target to rewrite or instrument.

## Important APIs/Data Structures
The file includes `stub.h`, defines a `static void foo()` that calls `printf("foo\n")`, and defines `main`. The important data structure is the internal linkage function symbol or local function body produced for `foo`.

## Control Flow
`main` calls `foo` and returns zero. `foo` performs one formatted print and returns. There are no branches beyond the call/return sequence.

## Dependencies
The source depends on `stub.h` providing a declaration for `printf` or compatible test stubs. The compiled binary depends on libc printing unless the test harness supplies a replacement.

## Integration Points
BOLT can use this input to validate entry patch generation, call target discovery, and behavior for local/static functions. The static `foo` is important because it may appear differently in symbol tables than an exported function.

## Risks
Compiler inlining can remove `foo`, defeating the intended entry-patching target. Header differences in `stub.h` can change declarations or linkage assumptions.

## Test/Build Signals
Signals are successful compilation, presence of both `main` and a local `foo` body when built with suitable options, and BOLT output showing a patchable entry without breaking the call from `main`.
