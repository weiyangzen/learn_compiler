# Research: sources/llvm-project/lld/test/COFF/dllexport.s

## Purpose
Tests dllexport-driven export and import-library generation. The local signals point at dllexport exports; targets i686-windows-msvc. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `_stdcall@8`, `@fastcall@8`, `vectorcall@@8`, `__underscored`, `_dllmain`, `_underscored`. Sections touched include `.drectve`, `_stdcall@8`, `_underscored`, `vectorcall@@8`. Important command-line surface includes `-filetype`, `-triple`, `-o`, `-safeseh:no`, `-entry:dllmain`, `-dll`, `-out:%t.dll`, `-implib:%t.lib`, `-check-prefix`, `-coff-exports`; plus 4 more.

## Control Flow
The lit script has 4 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`. The first pipeline starts with `llvm-mc -filetype=obj -triple=i686-windows-msvc %s -o %t.obj`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`. Target triples/machines observed: `i686-windows-msvc`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output.

## Risks
There are no inline FileCheck assertions in this file, so coverage depends on downstream tests using the fixture correctly. Import/export behavior depends on decoration, MinGW/MSVC mode, and archive extraction order.

## Test/Build Signals
Source size: 62 lines. Inline test signals: 4 `RUN:` line(s) and 0 check line(s). The test primarily relies on successful command completion or external command output checks.
