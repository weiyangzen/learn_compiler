# Research: sources/llvm-project/lld/test/COFF/build-id-sym.s

## Purpose
Checks build-id symbol and reproducible build-id emission. The local signals point at targets x86_64-windows-msvc. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `main`, `__buildid`. Sections touched include `.bss`. Important command-line surface includes `-triple`, `-filetype`, `-o`, `-debug:symtab`, `-entry:main`, `-build-id`, `-Brepro`, `-out:%t.exe`, `-guard:cf`, `-s`; plus 1 more.

## Control Flow
The lit script has 3 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `lld-link`, `FileCheck`, `llvm-objdump`. The first pipeline starts with `llvm-mc -triple=x86_64-windows-msvc -filetype=obj -o %t.obj %s`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `lld-link`, `FileCheck`, `llvm-objdump`. Target triples/machines observed: `x86_64-windows-msvc`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates.

## Test/Build Signals
Source size: 26 lines. Inline test signals: 3 `RUN:` line(s) and 8 check line(s). A representative assertion is `# CHECK: SYMBOL TABLE:`.
