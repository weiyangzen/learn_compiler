# Research: sources/llvm-project/lld/test/COFF/cfguard-weak-undef.s

## Purpose
Covers weak external and weak-definition symbol resolution. The local signals point at Control Flow Guard; weak externals; targets x86_64-windows-gnu. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `@feat.00`, `entry`, `funcs`. Sections touched include `.gfids$y`, `.giats$y`, `.gljmp$y`. Important command-line surface includes `-triple`, `-filetype`, `-o`, `/out:%t.exe`, `/entry:entry`, `/subsystem:console`, `/guard:cf`.

## Control Flow
The lit script has 2 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `lld-link`. The first pipeline starts with `llvm-mc -triple=x86_64-windows-gnu -filetype=obj -o %t.obj %s`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `lld-link`. Target triples/machines observed: `x86_64-windows-gnu`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. MinGW mode is part of the contract, especially for decoration, auto-export, and runtime-section conventions.

## Risks
There are no inline FileCheck assertions in this file, so coverage depends on downstream tests using the fixture correctly. Symbol resolution tests can regress when archive laziness, COMDAT selection, or weak alias precedence changes.

## Test/Build Signals
Source size: 27 lines. Inline test signals: 2 `RUN:` line(s) and 0 check line(s). The test primarily relies on successful command completion or external command output checks.
