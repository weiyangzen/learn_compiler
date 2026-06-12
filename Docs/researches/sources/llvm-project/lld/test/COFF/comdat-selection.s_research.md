# Research: sources/llvm-project/lld/test/COFF/comdat-selection.s

## Purpose
Tests coff comdat selection, directives, and related archive behavior. The local signals point at COMDAT selection; targets x86_64-pc-win32. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `symbol`. Sections touched include `.text$nm`. Important command-line surface includes `-e`, `-triple`, `-filetype`, `-o`, `/dll`, `/noentry`, `/nodefaultlib`, `-check-prefix`, `/force`, `/opt:noref`; plus 5 more.

## Control Flow
The lit script has 34 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `lld-link`, `FileCheck`, `llvm-objdump`, `not`, `sed`, `cat`, `env`. The first pipeline starts with `sed -e s/SEL/discard/ %s | llvm-mc -triple x86_64-pc-win32 -filetype=obj -o %t.discard.obj`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `lld-link`, `FileCheck`, `llvm-objdump`, `not`, `sed`, `cat`, `env`. Target triples/machines observed: `x86_64-pc-win32`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output.

## Risks
There are no inline FileCheck assertions in this file, so coverage depends on downstream tests using the fixture correctly. Symbol resolution tests can regress when archive laziness, COMDAT selection, or weak alias precedence changes.

## Test/Build Signals
Source size: 107 lines. Inline test signals: 34 `RUN:` line(s) and 0 check line(s). The test primarily relies on successful command completion or external command output checks.
