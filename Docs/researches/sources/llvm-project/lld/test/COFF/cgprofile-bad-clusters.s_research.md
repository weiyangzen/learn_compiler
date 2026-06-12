# Research: sources/llvm-project/lld/test/COFF/cgprofile-bad-clusters.s

## Purpose
Tests call-graph profile ordering, parsing, printing, and icf interactions. The local signals point at call-graph profile ordering; targets x86_64-pc-win32. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `A`, `D`, `E`, `C`, `B`, `F`, `G`, `H`, `I`. Sections touched include `.text`. Important command-line surface includes `-filetype`, `-triple`, `-o`, `/subsystem:console`, `/entry:A`, `/call-graph-ordering-file:%t.call_graph`, `/out:%t2`, `/debug:symtab`, `-numeric-sort`.

## Control Flow
The lit script has 10 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `lld-link`, `FileCheck`, `llvm-nm`, `echo`. The first pipeline starts with `llvm-mc -filetype=obj -triple=x86_64-pc-win32 %s -o %t`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `lld-link`, `FileCheck`, `llvm-nm`, `echo`. Target triples/machines observed: `x86_64-pc-win32`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates.

## Test/Build Signals
Source size: 61 lines. Inline test signals: 10 `RUN:` line(s) and 9 check line(s). A representative assertion is `# CHECK: 140001000 t H`.
