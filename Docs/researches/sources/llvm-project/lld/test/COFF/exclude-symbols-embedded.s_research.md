# Research: sources/llvm-project/lld/test/COFF/exclude-symbols-embedded.s

## Purpose
Tests mingw export exclusion switches and embedded exclusion directives. The local signals point at targets i686-win32-gnu. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `_sym1`, `_sym2`, `_sym3`, `sym1`. Sections touched include `.drectve`, `sym1`. Important command-line surface includes `-filetype`, `-triple`, `-o`, `-lldmingw`, `-dll`, `-out:%t.dll`, `-noentry`, `-coff-exports`, `-implicit-check-not`, `-exclude-symbols:sym2,unknownsym"`; plus 1 more.

## Control Flow
The lit script has 3 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`, `not`. The first pipeline starts with `llvm-mc -filetype=obj -triple=i686-win32-gnu %s -o %t.o`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`, `not`. Target triples/machines observed: `i686-win32-gnu`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. MinGW mode is part of the contract, especially for decoration, auto-export, and runtime-section conventions.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates. Import/export behavior depends on decoration, MinGW/MSVC mode, and archive extraction order.

## Test/Build Signals
Source size: 23 lines. Inline test signals: 3 `RUN:` line(s) and 1 check line(s). A representative assertion is `// CHECK: Name: sym1`.
