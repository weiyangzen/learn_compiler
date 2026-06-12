# Research: sources/llvm-project/lld/test/COFF/arm64x-export-all.s

## Purpose
Tests arm64x hybrid image behavior across arm64 and arm64ec inputs. The local signals point at ARM64X hybrid images; ARM64 PE/COFF; targets aarch64-windows, arm64ec-windows. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `sym`, `sym2`. Sections touched include `sym`, `sym2`. Important command-line surface includes `-filetype`, `-triple`, `-o`, `-machine:arm64x`, `-lldmingw`, `-dll`, `-noentry`, `-out:%t.dll`, `-coff-exports`, `-check-prefix`; plus 2 more.

## Control Flow
The lit script has 9 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`. The first pipeline starts with `llvm-mc -filetype=obj -triple=aarch64-windows %s -o %t.arm64.obj`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`. Referenced input fixtures: `%S/Inputs/loadconfig-arm64ec.s`, `%S/Inputs/loadconfig-arm64.s`. Target triples/machines observed: `aarch64-windows`, `arm64ec-windows`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. Hybrid ARM64/ARM64EC metadata, load configuration, and symbol naming are central integration surfaces.

## Risks
There are no inline FileCheck assertions in this file, so coverage depends on downstream tests using the fixture correctly. Architecture-specific encodings, thunk ranges, or machine-type flags make the test sensitive to target lowering details.

## Test/Build Signals
Source size: 68 lines. Inline test signals: 9 `RUN:` line(s) and 0 check line(s). The test primarily relies on successful command completion or external command output checks.
