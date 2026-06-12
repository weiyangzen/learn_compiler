# Research: sources/llvm-project/lld/test/COFF/arm64ec-invalid-name.s

## Purpose
Tests arm64ec hybrid abi linking, exports, load config, thunks, and name rules. The local signals point at ARM64EC hybrid ABI; ARM64 PE/COFF; targets arm64ec-windows. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include no exported symbols detected by the local scan. Important command-line surface includes `-filetype`, `-triple`, `-o`, `-machine:arm64ec`, `-dll`, `-noentry`, `-export:?func"`, `-out:%t.lib`.

## Control Flow
The lit script has 5 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `llvm-lib`, `lld-link`, `FileCheck`, `not`. The first pipeline starts with `llvm-mc -filetype=obj -triple=arm64ec-windows %s -o %t.obj`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `llvm-lib`, `lld-link`, `FileCheck`, `not`. Referenced input fixtures: `%S/Inputs/loadconfig-arm64ec.s`. Target triples/machines observed: `arm64ec-windows`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. Archive/import-library creation is part of the tested path. Hybrid ARM64/ARM64EC metadata, load configuration, and symbol naming are central integration surfaces.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates. Architecture-specific encodings, thunk ranges, or machine-type flags make the test sensitive to target lowering details.

## Test/Build Signals
Source size: 15 lines. Inline test signals: 5 `RUN:` line(s) and 1 check line(s). A representative assertion is `// CHECK: error: Invalid ARM64EC function name '?func'`.
