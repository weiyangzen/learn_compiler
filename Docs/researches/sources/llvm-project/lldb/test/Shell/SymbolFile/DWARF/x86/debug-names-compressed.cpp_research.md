# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/debug-names-compressed.cpp

## Purpose
This C++ shell test verifies that LLDB can still use a DWARF v5 `.debug_names` accelerator table after the linked executable's debug sections have been zlib-compressed. The program is intentionally tiny, with a single global `int foo`, so the test isolates symbol indexing rather than language semantics.

## Important APIs/Data Structures
The important structures are the generated DWARF v5 compile unit, `.debug_names` name index, and compressed ELF debug sections emitted by `ld.lld --compress-debug-sections=zlib`. The observable API is `lldb-test symbols --find=variable --name=foo`, which queries LLDB's symbol vendor and name-index lookup path.

## Control Flow
The file is compiled with `%clangxx -gdwarf-5 -gpubnames`, linked by `ld.lld`, and then inspected. `llvm-readobj --sections` first confirms compressed debug section naming/flags through the `NAMES` check prefix. LLDB then performs a variable lookup for `foo`, proving decompression happens before accelerator-table parsing.

## Dependencies
Requires `lld` and `zlib`. It depends on clang's DWARF v5 emission, lld's compressed debug section support, `llvm-readobj`, `lldb-test`, and FileCheck.

## Integration Points
This test sits at the boundary between LLVM object/linker output and LLDB's SymbolFileDWARF accelerator path. It is relevant to debug-section decompression, `.debug_names` parsing, and variable lookup by name.

## Risks
A regression could make LLDB ignore compressed `.debug_names`, fall back incorrectly, or fail to locate `foo`. The test is sensitive to section compression naming and to compiler line-number placement used in the `decl` expectation.

## Test and Build Signals
Passing signals are a detected compressed debug-names section and exactly one variable result for `foo` with type `int` and a declaration in `debug-names-compressed.cpp`.
