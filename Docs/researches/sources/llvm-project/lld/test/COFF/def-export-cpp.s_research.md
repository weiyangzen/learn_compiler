# Research: sources/llvm-project/lld/test/COFF/def-export-cpp.s

## Purpose
Tests .def-file export decoration and import-library generation. The local signals point at .def exports; targets x86_64-windows-msvc. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `dllmain`, `GetPathOnDisk`. Sections touched include `GetPathOnDisk`. Important command-line surface includes `-filetype`, `-triple`, `-o`, `-lib`, `-out:%t/archive.lib`, `-e`, `-entry:dllmain`, `-dll`, `-def:%t.def`, `-out:%t/foo.dll`; plus 3 more.

## Control Flow
The lit script has 8 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `split-file`, `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`, `echo`. The first pipeline starts with `split-file %s %t`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `split-file`, `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`, `echo`. Target triples/machines observed: `x86_64-windows-msvc`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output.

## Risks
There are no inline FileCheck assertions in this file, so coverage depends on downstream tests using the fixture correctly. Import/export behavior depends on decoration, MinGW/MSVC mode, and archive extraction order.

## Test/Build Signals
Source size: 37 lines. Inline test signals: 8 `RUN:` line(s) and 0 check line(s). The test primarily relies on successful command completion or external command output checks.
