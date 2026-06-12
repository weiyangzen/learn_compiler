# Research: sources/llvm-project/lld/test/COFF/export-all-lto.ll

## Purpose
Tests automatic export discovery from lto bitcode. The local signals point at LLVM bitcode/LTO; targets =, x86_64-w64-windows-gnu. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
LLVM IR entities include `entry`, `MyLibFunc`, `MyComdatFunc`, `MyExtData`. The IR declares target information through `=`, `x86_64-w64-windows-gnu`. Important command-line surface includes `-o`, `-lldmingw`, `-dll`, `-out:%t.dll`, `-noentry`, `-output-def:%t.def`, `-implib:%t.lib`, `-coff-exports`, `-check-prefix`.

## Control Flow
The lit script has 5 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-as`, `lld-link`, `FileCheck`, `llvm-readobj`, `llvm-nm`, `grep`, `cat`. The first pipeline starts with `llvm-as %s -o %t.bc`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-as`, `lld-link`, `FileCheck`, `llvm-readobj`, `llvm-nm`, `grep`, `cat`. Target triples/machines observed: `=`, `x86_64-w64-windows-gnu`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. LLVM bitcode/object generation feeds LTO or machine-code linking. MinGW mode is part of the contract, especially for decoration, auto-export, and runtime-section conventions.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates. LTO tests are sensitive to symbol visibility, COMDAT linkage, target triples, and bitcode reader/writer changes.

## Test/Build Signals
Source size: 40 lines. Inline test signals: 5 `RUN:` line(s) and 3 check line(s). A representative assertion is `; CHECK: Name: MyComdatFunc`.
