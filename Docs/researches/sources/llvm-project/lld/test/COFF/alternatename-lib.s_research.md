# Research: sources/llvm-project/lld/test/COFF/alternatename-lib.s

## Purpose
Tests `/alternatename` fallback symbol resolution and archive interactions. The local signals point at targets x86_64-windows. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `aa`, `b`, `d`. Sections touched include `.drectve`. Important command-line surface includes `-filetype`, `-triple`, `-o`, `-out:aa.lib`, `-out:b.lib`, `-alternatename`, `-out:out.dll`, `-dll`, `-noentry`, `-machine:amd64`; plus 5 more.

## Control Flow
The lit script has 9 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `split-file`, `llvm-mc`, `llvm-lib`, `lld-link`, `not`. The first pipeline starts with `split-file %s %t.dir && cd %t.dir`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `split-file`, `llvm-mc`, `llvm-lib`, `lld-link`, `not`. Target triples/machines observed: `x86_64-windows`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. Archive/import-library creation is part of the tested path.

## Risks
There are no inline FileCheck assertions in this file, so coverage depends on downstream tests using the fixture correctly.

## Test/Build Signals
Source size: 43 lines. Inline test signals: 9 `RUN:` line(s) and 0 check line(s). The test primarily relies on successful command completion or external command output checks.
