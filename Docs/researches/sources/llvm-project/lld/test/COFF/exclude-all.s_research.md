# Research: sources/llvm-project/lld/test/COFF/exclude-all.s

## Purpose
Tests mingw export exclusion switches and embedded exclusion directives. The local signals point at targets i686-windows-gnu. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `_DllMainCRTStartup@12`, `_foobar`, `_dataSym`, `exportfn3`. Sections touched include `.global`, `exportfn3`. Important command-line surface includes `-triple`, `-filetype`, `-o`, `-lldmingw`, `-exclude-all-symbols`, `-dll`, `-out:%t.dll`, `-coff-exports`, `-check-prefix`, `-safeseh:no`; plus 2 more.

## Control Flow
The lit script has 6 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `yaml2obj`, `lld-link`, `FileCheck`, `llvm-readobj`. The first pipeline starts with `llvm-mc -triple=i686-windows-gnu %s -filetype=obj -o %t.obj`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `yaml2obj`, `lld-link`, `FileCheck`, `llvm-readobj`. Referenced input fixtures: `%p/Inputs/export.yaml`. Target triples/machines observed: `i686-windows-gnu`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. yaml2obj bridges declarative COFF object data into binary test inputs. MinGW mode is part of the contract, especially for decoration, auto-export, and runtime-section conventions.

## Risks
There are no inline FileCheck assertions in this file, so coverage depends on downstream tests using the fixture correctly. Import/export behavior depends on decoration, MinGW/MSVC mode, and archive extraction order.

## Test/Build Signals
Source size: 31 lines. Inline test signals: 6 `RUN:` line(s) and 0 check line(s). The test primarily relies on successful command completion or external command output checks.
