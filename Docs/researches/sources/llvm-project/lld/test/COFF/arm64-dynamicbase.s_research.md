# Research: sources/llvm-project/lld/test/COFF/arm64-dynamicbase.s

## Purpose
Checks rejection of incompatible dynamicbase settings on arm64-family targets. The local signals point at ARM64 PE/COFF; targets aarch64-windows, arm64ec-windows. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `_start`. Important command-line surface includes `-filetype`, `-triple`, `-o`, `-entry:_start`, `-subsystem:console`, `-out:%t.exe`, `-dynamicbase:no`, `-machine:arm64ec`, `-check-prefix`, `-machine:arm64x`; plus 2 more.

## Control Flow
The lit script has 7 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `lld-link`, `FileCheck`, `not`. The first pipeline starts with `llvm-mc -filetype=obj -triple=aarch64-windows %s -o %t.obj`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `lld-link`, `FileCheck`, `not`. Target triples/machines observed: `aarch64-windows`, `arm64ec-windows`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates. Architecture-specific encodings, thunk ranges, or machine-type flags make the test sensitive to target lowering details.

## Test/Build Signals
Source size: 16 lines. Inline test signals: 7 `RUN:` line(s) and 1 check line(s). A representative assertion is `# CHECK: dynamicbase:no is not compatible with arm64`.
