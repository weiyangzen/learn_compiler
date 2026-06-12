# Research: sources/llvm-project/lld/test/COFF/arm64x-includeoptional.s

## Purpose
Tests arm64x hybrid image behavior across arm64 and arm64ec inputs. The local signals point at ARM64X hybrid images; ARM64 PE/COFF; targets aarch64-windows, arm64ec-windows. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `sym`. Sections touched include `.test`. Important command-line surface includes `-filetype`, `-triple`, `-o`, `-machine:arm64x`, `-out:%t-test.lib`, `-dll`, `-noentry`, `-out:%t.dll`, `-includeoptional:sym`, `-hex-dump`; plus 2 more.

## Control Flow
The lit script has 9 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `llvm-lib`, `lld-link`, `FileCheck`, `llvm-readobj`. The first pipeline starts with `llvm-mc -filetype=obj -triple=aarch64-windows %s -o %t.arm64.obj`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `llvm-lib`, `lld-link`, `FileCheck`, `llvm-readobj`. Referenced input fixtures: `%S/Inputs/loadconfig-arm64ec.s`, `%S/Inputs/loadconfig-arm64.s`. Target triples/machines observed: `aarch64-windows`, `arm64ec-windows`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. Archive/import-library creation is part of the tested path. Hybrid ARM64/ARM64EC metadata, load configuration, and symbol naming are central integration surfaces.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates. Architecture-specific encodings, thunk ranges, or machine-type flags make the test sensitive to target lowering details.

## Test/Build Signals
Source size: 20 lines. Inline test signals: 9 `RUN:` line(s) and 1 check line(s). A representative assertion is `// CHECK: 0x180004000 01000000 01000000`.
