# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/find-basic-function.cpp

## Purpose
This test validates `lldb-test symbols --find=function` behavior for free functions, namespace functions, member functions, local functions/classes, mangled names, contexts, and no-result queries.

## Important APIs/data structures
The source defines several `foo` overload-like entries across global, namespace, class, and local scopes, along with `_start` for ELF linking. The main APIs are `--find=function`, `--function-flags=base|method|full`, `--context`, `--regex`, and mangled-name searches.

## Control flow
The file is compiled and linked for Linux without pubnames, compiled for macOS, and compiled again with DWARF v5 pubnames. Each build is searched through `lldb-test` and checked with separate prefixes.

## Dependencies
It requires `lld`, `%clangxx`, `ld.lld`, `llvm-readobj`, `lldb-test`, and `FileCheck`.

## Integration points
It exercises LLDB's function-name indexes, accelerator table usage, demangled/mangled matching, compiler-context reporting, and platform differences between ELF/DWARF and Mach-O/DWARF objects.

## Risks
Search filters may accidentally mix methods with free functions, miss namespace-qualified results, or return different results depending on whether accelerator tables are present.

## Test/build signals
Expected signals include correct counts for base, method, and full searches, successful mangled lookups for `_Z3fooi` and class/namespace methods, context-enriched output, and empty results for `not_there`.
