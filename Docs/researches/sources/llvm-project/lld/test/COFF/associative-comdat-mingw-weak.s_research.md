# Research: sources/llvm-project/lld/test/COFF/associative-comdat-mingw-weak.s

## Purpose
Tests associative comdat selection and retention behavior. The local signals point at COMDAT selection; weak externals; targets x86_64-windows-gnu. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `main`, `foo`, `bar`. Sections touched include `.xdata$foo`, `.xdata$bar`, `.text$foo`, `.text$bar`, `.rdata`, `foo`. Important command-line surface includes `-triple`, `-filetype`, `-o`, `-symbols`, `-check-prefix`, `-lldmingw`, `-entry:main`, `-out:%t.exe`, `-lldmap:%t.map`, `-verbose`; plus 1 more.

## Control Flow
The lit script has 4 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`. The first pipeline starts with `llvm-mc -triple=x86_64-windows-gnu %s -filetype=obj -o %t.obj`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`. Target triples/machines observed: `x86_64-windows-gnu`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. MinGW mode is part of the contract, especially for decoration, auto-export, and runtime-section conventions.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates. Symbol resolution tests can regress when archive laziness, COMDAT selection, or weak alias precedence changes.

## Test/Build Signals
Source size: 63 lines. Inline test signals: 4 `RUN:` line(s) and 5 check line(s). A representative assertion is `# CHECK: Sections [`.
