# Research: sources/llvm-project/lld/test/COFF/autoimport-arm64-code.s

## Purpose
Tests mingw automatic import rewriting for code, data, debug, gc, and warning cases. The local signals point at ARM64 PE/COFF; MinGW auto-import; targets aarch64-windows-gnu. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `main`. Important command-line surface includes `-e`, `-triple`, `-filetype`, `-o`, `-out:%t-lib.dll`, `-dll`, `-lldmingw`, `-implib:%t-lib.lib`, `-out:%t.exe`, `-entry:main`.

## Control Flow
The lit script has 5 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `lld-link`, `FileCheck`, `not`, `echo`, `cat`. The first pipeline starts with `echo -e ".global variable\n.global DllMainCRTStartup\n.text\nDllMainCRTStartup:\nret\n.data\nvariable:\n.long 42" > %t-lib.s`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `lld-link`, `FileCheck`, `not`, `echo`, `cat`. Target triples/machines observed: `aarch64-windows-gnu`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. MinGW mode is part of the contract, especially for decoration, auto-export, and runtime-section conventions.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates. Architecture-specific encodings, thunk ranges, or machine-type flags make the test sensitive to target lowering details. Import/export behavior depends on decoration, MinGW/MSVC mode, and archive extraction order.

## Test/Build Signals
Source size: 18 lines. Inline test signals: 5 `RUN:` line(s) and 2 check line(s). A representative assertion is `# CHECK: error: unable to automatically import from variable with relocation type IMAGE_REL_ARM64_PAGEBASE_REL21`.
