# Research: sources/llvm-project/lld/test/COFF/cfguard-off-instrumented.s

## Purpose
Tests control flow guard metadata handling. The local signals point at Control Flow Guard; targets x86_64-windows. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `@feat.00`. Sections touched include `.test`. Important command-line surface includes `-filetype`, `-triple`, `-o`, `-out:%t1.dll`, `-dll`, `-noentry`, `-out:%t2.dll`, `-guard:no`, `-hex-dump`.

## Control Flow
The lit script has 5 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`. The first pipeline starts with `llvm-mc -filetype=obj -triple=x86_64-windows %s -o %t.obj`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`. Target triples/machines observed: `x86_64-windows`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates.

## Test/Build Signals
Source size: 22 lines. Inline test signals: 5 `RUN:` line(s) and 1 check line(s). A representative assertion is `// CHECK: 0x180001000 00010000`.
