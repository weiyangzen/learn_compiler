# Research: sources/llvm-project/lld/test/COFF/entry-inference-mingw.s

## Purpose
Tests entry-point inference and weak external entry resolution. The local signals point at entry-point selection; targets x86_64-windows-gnu. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `mainCRTStartup`, `WinMainCRTStartup`, `main`, `wmain`, `wmainCRTStartup`, `wWinMainCRTStartup`, `foo`. Important command-line surface includes `-triple`, `-filetype`, `-o`, `-lldmingw`, `-out:%t-default.exe`, `-allow-empty`, `-check-prefix`, `-out:%t-cui.exe`, `-subsystem:console`, `-out:%t-gui.exe`; plus 2 more.

## Control Flow
The lit script has 7 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`, `sed`. The first pipeline starts with `llvm-mc -triple=x86_64-windows-gnu %s -filetype=obj -o %t.o`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`, `sed`. Target triples/machines observed: `x86_64-windows-gnu`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. MinGW mode is part of the contract, especially for decoration, auto-export, and runtime-section conventions.

## Risks
There are no inline FileCheck assertions in this file, so coverage depends on downstream tests using the fixture correctly.

## Test/Build Signals
Source size: 44 lines. Inline test signals: 7 `RUN:` line(s) and 0 check line(s). The test primarily relies on successful command completion or external command output checks.
