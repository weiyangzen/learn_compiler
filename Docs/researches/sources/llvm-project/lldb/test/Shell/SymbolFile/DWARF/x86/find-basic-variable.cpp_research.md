# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/find-basic-variable.cpp

## Purpose
This test verifies variable lookup by name, regular expression, compiler context, missing name, and accelerator-backed indexes.

## Important APIs/data structures
The source declares variables named `foo` across several scopes and likely includes nonmatching nearby variables. The key command is `lldb-test symbols --find=variable`, optionally with `--regex` and `--context`.

## Control flow
The same source is built as Linux ELF without pubnames, Mach-O DWARF, and Linux DWARF v5 with pubnames. Each build is searched with direct, regex, contextual, and negative queries.

## Dependencies
It requires `lld`, `%clangxx`, `ld.lld`, `llvm-readobj`, `lldb-test`, and `FileCheck`.

## Integration points
This test exercises LLDB's global/static/local variable indexing, name regex matching, accelerator table use, and context-sensitive result formatting.

## Risks
Variable lookup can overmatch nonvariables, miss namespace/class statics, or diverge between full-DWARF scanning and `.debug_names` lookup.

## Test/build signals
Passing output includes expected variable counts for `foo`, a regex result set, context annotations where requested, an empty result for `not_there`, and names-section checks in the pubnames configuration.
