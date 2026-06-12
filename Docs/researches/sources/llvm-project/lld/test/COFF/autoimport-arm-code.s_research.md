# Research: sources/llvm-project/lld/test/COFF/autoimport-arm-code.s

## Purpose
Tests mingw automatic import rewriting for code, data, debug, gc, and warning cases. The local signals point at MinGW auto-import; targets armv7-windows-gnu. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `main`. Important command-line surface includes `-e`, `-triple`, `-filetype`, `-o`, `-out:%t-lib.dll`, `-dll`, `-lldmingw`, `-implib:%t-lib.lib`, `-out:%t.exe`, `-entry:main`.

## Control Flow
The lit script has 5 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `lld-link`, `FileCheck`, `not`, `echo`, `cat`. The first pipeline starts with `echo -e ".global variable\n.global DllMainCRTStartup\n.thumb\n.text\nDllMainCRTStartup:\nbx lr\n.data\nvariable:\n.long 42" > %t-lib.s`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `lld-link`, `FileCheck`, `not`, `echo`, `cat`. Target triples/machines observed: `armv7-windows-gnu`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. MinGW mode is part of the contract, especially for decoration, auto-export, and runtime-section conventions.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates. Import/export behavior depends on decoration, MinGW/MSVC mode, and archive extraction order.

## Test/Build Signals
Source size: 19 lines. Inline test signals: 5 `RUN:` line(s) and 1 check line(s). A representative assertion is `# CHECK: error: unable to automatically import from variable with relocation type IMAGE_REL_ARM_MOV32T`.
