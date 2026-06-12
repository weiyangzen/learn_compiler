# Research: sources/llvm-project/lld/test/COFF/duplicate-imp-func.s

## Purpose
Tests duplicate symbol diagnostics and tolerated duplicate absolute definitions. The local signals point at duplicate symbol diagnostics; targets x86_64-windows-gnu. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `libfunc`, `helper1`, `helper2`, `__imp_libfunc`, `main`. Important command-line surface includes `-e`, `-triple`, `-filetype`, `-o`, `-lldmingw`, `-dll`, `-out:%t.lib.dll`, `-entry:libfunc`, `-implib:%t.lib.dll.a`, `-out:%t.main.exe`; plus 1 more.

## Control Flow
The lit script has 11 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `llvm-ar`, `lld-link`, `not`, `echo`. The first pipeline starts with `echo -e ".globl libfunc\n.text\nlibfunc:\nret" > %t.lib.s`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `llvm-ar`, `lld-link`, `not`, `echo`. Target triples/machines observed: `x86_64-windows-gnu`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. Archive/import-library creation is part of the tested path. MinGW mode is part of the contract, especially for decoration, auto-export, and runtime-section conventions.

## Risks
There are no inline FileCheck assertions in this file, so coverage depends on downstream tests using the fixture correctly. Symbol resolution tests can regress when archive laziness, COMDAT selection, or weak alias precedence changes.

## Test/Build Signals
Source size: 43 lines. Inline test signals: 11 `RUN:` line(s) and 0 check line(s). The test primarily relies on successful command completion or external command output checks.
