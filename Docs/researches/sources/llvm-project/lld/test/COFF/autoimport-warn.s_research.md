# Research: sources/llvm-project/lld/test/COFF/autoimport-warn.s

## Purpose
Tests mingw automatic import rewriting for code, data, debug, gc, and warning cases. The local signals point at MinGW auto-import; targets x86_64-windows-gnu. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `main`, `_pei386_runtime_relocator`, `relocs`. Sections touched include `.rdata$.refptr.variable1`. Important command-line surface includes `-e`, `-m`, `-d`, `-D`, `-l`, `-triple`, `-filetype`, `-o`, `-lldmingw`, `-out:%t.exe`; plus 2 more.

## Control Flow
The lit script has 4 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `lld-link`, `FileCheck`, `echo`, `cat`. The first pipeline starts with `echo -e "EXPORTS\nvariable1 DATA\nvariable2 DATA" > %t-lib.def`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `lld-link`, `FileCheck`, `echo`, `cat`. Target triples/machines observed: `x86_64-windows-gnu`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. MinGW mode is part of the contract, especially for decoration, auto-export, and runtime-section conventions.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates. Import/export behavior depends on decoration, MinGW/MSVC mode, and archive extraction order.

## Test/Build Signals
Source size: 32 lines. Inline test signals: 4 `RUN:` line(s) and 3 check line(s). A representative assertion is `# CHECK-NOT: runtime pseudo relocation {{.*}} against symbol variable1`.
