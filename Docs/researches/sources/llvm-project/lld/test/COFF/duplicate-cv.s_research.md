# Research: sources/llvm-project/lld/test/COFF/duplicate-cv.s

## Purpose
Tests duplicate symbol diagnostics and tolerated duplicate absolute definitions. The local signals point at duplicate symbol diagnostics; targets x86_64-windows-msvc. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `main`. Sections touched include `.text`, `.debug$S`. Important command-line surface includes `-triple`, `-filetype`, `-o`, `/out:%t.exe`.

## Control Flow
The lit script has 3 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `lld-link`, `FileCheck`, `not`, `cat`. The first pipeline starts with `llvm-mc -triple=x86_64-windows-msvc -filetype=obj -o %t.obj %s`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `lld-link`, `FileCheck`, `not`, `cat`. Target triples/machines observed: `x86_64-windows-msvc`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates. Debug-data tests can fail from record layout or path normalization changes even when linked code is otherwise valid. Symbol resolution tests can regress when archive laziness, COMDAT selection, or weak alias precedence changes.

## Test/Build Signals
Source size: 30 lines. Inline test signals: 3 `RUN:` line(s) and 4 check line(s). A representative assertion is `# CHECK: error: duplicate symbol: main`.
