# Research: sources/llvm-project/lld/test/COFF/dllexport-mingw.s

## Purpose
Tests dllexport-driven export and import-library generation. The local signals point at dllexport exports; targets i686-windows-gnu. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `_main`, `_func`, `__underscoredFunc`. Sections touched include `.drectve`. Important command-line surface includes `-triple`, `-filetype`, `-o`, `-lldmingw`, `-dll`, `-out:%t.dll`, `-entry:main`, `-implib:%t.lib`, `-export:func`, `-export:_underscoredFunc"`.

## Control Flow
The lit script has 3 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`. The first pipeline starts with `llvm-mc -triple=i686-windows-gnu %s -filetype=obj -o %t.obj`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`. Target triples/machines observed: `i686-windows-gnu`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. MinGW mode is part of the contract, especially for decoration, auto-export, and runtime-section conventions.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates. Import/export behavior depends on decoration, MinGW/MSVC mode, and archive extraction order.

## Test/Build Signals
Source size: 24 lines. Inline test signals: 3 `RUN:` line(s) and 4 check line(s). A representative assertion is `# CHECK: Symbol: __imp___underscoredFunc`.
