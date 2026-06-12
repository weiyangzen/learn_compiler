# Research: sources/llvm-project/lld/test/COFF/directives.s

## Purpose
Tests parsing and enforcement of coff `.drectve` linker directives. The local signals point at targets x86_64-windows. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `entry`, `exportfn1`, `exportfn2`, `exportfn3`, `exportfn4`, `exportfn5`, `exportfn6`. Sections touched include `.drectve`. Important command-line surface includes `-triple`, `-filetype`, `-o`, `-dll`, `-out:%t.dll`, `-entry:entry`, `-subsystem:console`, `-p`, `-export:exportfn1`, `-export:exportfn2"`; plus 4 more.

## Control Flow
The lit script has 3 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `lld-link`, `FileCheck`, `llvm-objdump`. The first pipeline starts with `llvm-mc -triple=x86_64-windows %s -filetype=obj -o %t.obj`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `lld-link`, `FileCheck`, `llvm-objdump`. Target triples/machines observed: `x86_64-windows`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates.

## Test/Build Signals
Source size: 45 lines. Inline test signals: 3 `RUN:` line(s) and 9 check line(s). A representative assertion is `# CHECK: Export Table:`.
