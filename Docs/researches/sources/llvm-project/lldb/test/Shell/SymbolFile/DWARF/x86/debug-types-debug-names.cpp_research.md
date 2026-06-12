# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/debug-types-debug-names.cpp

## Purpose
This C++ test checks that LLDB can use `.debug_names` when debug types are emitted into type units. It focuses on type lookup for a nested `stype` across base-name, partially qualified, and fully qualified queries.

## Important APIs/Data Structures
The source defines nested namespaces/classes sufficient to produce a type named `stype`. Important structures are clang-generated DWARF v5 type units from `-fdebug-types-section`, accelerator entries from `-gpubnames`, and LLDB type lookup commands.

## Control Flow
The file is compiled with `%clangxx -gdwarf-5 -fdebug-types-section -gpubnames -fno-limit-debug-info`, linked with `ld.lld`, and queried three times: `type lookup stype`, `type lookup bar::stype`, and `type lookup foo::bar::stype`. Each FileCheck prefix validates a different qualification path.

## Dependencies
Requires `lld`. Depends on clang's type-unit emission, lld linking, LLDB type lookup, and FileCheck.

## Integration Points
This integrates `.debug_names` with LLDB's type map, namespace-qualified lookup, and type-unit loading. It is relevant when LLDB must find types that are not ordinary compile-unit DIEs.

## Risks
Risks include accelerator entries pointing at type-unit DIEs being ignored, partial qualification not matching, or over-eager lookup returning ambiguous unrelated types.

## Test and Build Signals
Passing is indicated by all three LLDB invocations finding the expected `stype` representation under the `BASE`, `PART`, and `FULL` check prefixes.
