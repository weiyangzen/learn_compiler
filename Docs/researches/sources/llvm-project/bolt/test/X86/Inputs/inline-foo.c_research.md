# Research: sources/llvm-project/bolt/test/X86/Inputs/inline-foo.c

## Purpose
This C fixture provides a tiny out-of-line function for BOLT tests related to inlining, symbol provenance, and cross-file source attribution.

## Important APIs/Data Structures
The file includes `stub.h` and defines `void foo()`. The only runtime API used is `puts`, called with the string literal `"Hello world!\n"`.

## Control Flow
`foo` has a single straight-line path: enter the function, call `puts`, and return to its caller.

## Dependencies
The source depends on `stub.h` for the declaration or shim of `puts`. It also depends on the C compiler and libc-compatible output behavior when built into a test binary.

## Integration Points
This file pairs naturally with `inline-main.c`, where `main` calls `foo`. In BOLT tests, the pair can establish a small binary with distinct compilation units, a call edge, and debug/source metadata for inlining or function reordering checks.

## Risks
Because the function is minimal, optimizations can inline or remove it if the test build flags are not controlled. The newline inside the string literal may affect exact output expectations if a test compares text literally.

## Test/Build Signals
A useful signal is a binary containing a callable `foo` symbol or expected debug entry, depending on optimization flags. Runtime output should include the hello-world string when `main` calls `foo`.
