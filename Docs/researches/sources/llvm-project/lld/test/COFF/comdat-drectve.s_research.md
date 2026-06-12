# Research: sources/llvm-project/lld/test/COFF/comdat-drectve.s

## Purpose
Tests coff comdat selection, directives, and related archive behavior. The local signals point at COMDAT selection; targets x86_64-windows-gnu. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `exportedFunc`, `mainCRTStartup`, `export_chkstk`. Sections touched include `.drectve`, `exportedFunc`. Important command-line surface includes `-triple`, `-filetype`, `-o`, `-out:%t.exe`, `-debug:symtab`, `-subsystem:console`, `-coff-exports`, `-fsanitize`, `-export:exportedFunc";`, `-export:exportedFunc"`.

## Control Flow
The lit script has 3 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`, `sed`. The first pipeline starts with `llvm-mc -triple=x86_64-windows-gnu %s -filetype=obj -o %t.obj`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`, `sed`. Target triples/machines observed: `x86_64-windows-gnu`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. MinGW mode is part of the contract, especially for decoration, auto-export, and runtime-section conventions.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates. Symbol resolution tests can regress when archive laziness, COMDAT selection, or weak alias precedence changes.

## Test/Build Signals
Source size: 31 lines. Inline test signals: 3 `RUN:` line(s) and 1 check line(s). A representative assertion is `# CHECK: Name: exportedFunc`.
