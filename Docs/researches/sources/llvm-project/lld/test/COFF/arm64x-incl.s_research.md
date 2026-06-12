# Research: sources/llvm-project/lld/test/COFF/arm64x-incl.s

## Purpose
Tests arm64x hybrid image behavior across arm64 and arm64ec inputs. The local signals point at ARM64X hybrid images; ARM64 PE/COFF; targets arm64ec-windows, aarch64-windows. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `sym`. Sections touched include `.test`, `.drectve`. Important command-line surface includes `-filetype`, `-triple`, `-o`, `-machine:arm64x`, `-out:sym.lib`, `-include`, `-out:out-arg.dll`, `-dll`, `-noentry`, `-include:sym`; plus 8 more.

## Control Flow
The lit script has 26 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `split-file`, `llvm-mc`, `llvm-lib`, `lld-link`, `FileCheck`, `llvm-readobj`, `not`. The first pipeline starts with `split-file %s %t.dir && cd %t.dir`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `split-file`, `llvm-mc`, `llvm-lib`, `lld-link`, `FileCheck`, `llvm-readobj`, `not`. Referenced input fixtures: `%S/Inputs/loadconfig-arm64ec.s`, `%S/Inputs/loadconfig-arm64.s`. Target triples/machines observed: `arm64ec-windows`, `aarch64-windows`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. Archive/import-library creation is part of the tested path. Hybrid ARM64/ARM64EC metadata, load configuration, and symbol naming are central integration surfaces.

## Risks
There are no inline FileCheck assertions in this file, so coverage depends on downstream tests using the fixture correctly. Architecture-specific encodings, thunk ranges, or machine-type flags make the test sensitive to target lowering details.

## Test/Build Signals
Source size: 67 lines. Inline test signals: 26 `RUN:` line(s) and 0 check line(s). The test primarily relies on successful command completion or external command output checks.
