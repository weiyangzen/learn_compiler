# Research: sources/llvm-project/lld/test/COFF/edata.s

## Purpose
Tests export-directory emission and duplicate export warning behavior. The local signals point at targets x86_64-mingw32. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `myfunc`, `otherfunc`, `exports`, `names`, `nameordinals`, `functions`, `funcname_myfunc`, `name`. Sections touched include `.edata`, `myfunc`. Important command-line surface includes `-filetype`, `-triple`, `-o`, `-lldmingw`, `-dll`, `-out:%t.dll`, `-entry:__ImageBase`, `-allow-empty`, `-check-prefix`, `-coff-exports`; plus 1 more.

## Control Flow
The lit script has 5 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`, `not`. The first pipeline starts with `llvm-mc -filetype=obj -triple=x86_64-mingw32 -o %t.o %s`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`, `not`. Target triples/machines observed: `x86_64-mingw32`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates. Import/export behavior depends on decoration, MinGW/MSVC mode, and archive extraction order.

## Test/Build Signals
Source size: 61 lines. Inline test signals: 5 `RUN:` line(s) and 6 check line(s). A representative assertion is `# CHECK: Export {`.
