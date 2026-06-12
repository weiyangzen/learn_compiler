# Research: sources/llvm-project/compiler-rt/lib/asan/asan_ignorelist.txt

## Purpose
This text file is the default ASan ignorelist used to disable instrumentation for known problematic functions, sources, globals, or types.

## Important APIs/Data Structures
The file uses sanitizer ignorelist directives such as `fun:`, `src:`, `global:`, and `type:`. The active entry suppresses instrumentation for `*_Find_elem@*@std*`, a Visual Studio library function with a known stack-buffer-overflow pattern.

## Control Flow
There is no runtime control flow. The compiler consumes this file when passed through `-fsanitize-ignorelist=<path>` or when packaged as a default ignorelist.

## Dependencies
It depends on the sanitizer ignorelist parser and compiler instrumentation pipeline, not on ASan runtime code.

## Integration Points
The ignorelist influences which code is instrumented before linking. It can prevent noisy diagnostics from system or standard library functions that ASan cannot usefully report.

## Risks
Ignorelist entries reduce detection coverage and can hide real bugs if too broad. The MSVC-specific symbol pattern is intentionally narrow but depends on decorated-name stability.

## Test/Build Signals
Compiler tests should verify ignorelist parsing and that matching functions are not instrumented. Runtime signal is absence of the documented false positive in affected Visual Studio library code.
