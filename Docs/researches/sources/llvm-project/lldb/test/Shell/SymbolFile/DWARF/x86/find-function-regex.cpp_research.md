# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/find-function-regex.cpp

## Purpose
This test checks regex-based function lookup for a simple pattern that should match selected free and namespace functions while excluding a nearby nonmatch.

## Important APIs/data structures
The file defines `foo()`, `ffo()`, `bar::foo()`, and `fof()`. The command under test is `lldb-test symbols --regex --name=f.o --find=function`.

## Control flow
The test builds Linux without pubnames, Mach-O DWARF, and Linux DWARF v5 with pubnames, then runs the same regex lookup on each artifact.

## Dependencies
It requires `lld`, `%clangxx`, `ld.lld`, `llvm-readobj`, `lldb-test`, and `FileCheck`.

## Integration points
It tests LLDB function-name indexes, regex filtering after symbol lookup, demangled display, and accelerator-table consistency.

## Risks
Regex matching can be applied to the wrong name form, include `fof()` unexpectedly, or fail for namespace-qualified functions.

## Test/build signals
The expected result is exactly three functions: `foo()`, `ffo()`, and `bar::foo()`, with their mangled names, plus a `.debug_names` check for the accelerated build.
