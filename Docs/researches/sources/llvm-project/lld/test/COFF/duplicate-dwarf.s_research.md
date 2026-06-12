# Research: sources/llvm-project/lld/test/COFF/duplicate-dwarf.s

## Purpose
Tests duplicate symbol diagnostics and tolerated duplicate absolute definitions. The local signals point at duplicate symbol diagnostics; targets i686-windows-gnu. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `__Z4funcv`, `_var`, `__ZN1A12namespaceVarE`, `Lfunc_begin0`, `Lfunc_end0`, `Linfo_string`, `Linfo_string0`, `Linfo_string1`, `Linfo_string2`, `Linfo_string3`, `Linfo_string4`, `Linfo_string5`; plus 8 more. Sections touched include `.debug_str`, `.debug_abbrev`, `.debug_info`, `.debug_line`. Important command-line surface includes `-triple`, `-filetype`, `-o`, `-lldmingw`, `-out:%t.exe`, `-entry:_Z4funcv`, `/path`.

## Control Flow
The lit script has 3 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `lld-link`, `FileCheck`, `not`, `cat`. The first pipeline starts with `llvm-mc -triple=i686-windows-gnu -filetype=obj -o %t.o %s`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `lld-link`, `FileCheck`, `not`, `cat`. Target triples/machines observed: `i686-windows-gnu`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. MinGW mode is part of the contract, especially for decoration, auto-export, and runtime-section conventions.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates. Debug-data tests can fail from record layout or path normalization changes even when linked code is otherwise valid. Symbol resolution tests can regress when archive laziness, COMDAT selection, or weak alias precedence changes.

## Test/Build Signals
Source size: 213 lines. Inline test signals: 3 `RUN:` line(s) and 17 check line(s). A representative assertion is `# CHECK: error: duplicate symbol: func()`.
