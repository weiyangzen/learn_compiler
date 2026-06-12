# Research: sources/llvm-project/lld/test/COFF/arm64x-symtab.s

## Purpose
Tests arm64x hybrid image behavior across arm64 and arm64ec inputs. The local signals point at ARM64X hybrid images; ARM64 PE/COFF; targets aarch64-windows, arm64ec-windows, x86_64-windows. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `__icall_helper_arm64ec`, `sym`, `LIBRARY`. Important command-line surface includes `-filetype`, `-triple`, `-o`, `-machine:arm64x`, `-out:sym.lib`, `-machine:amd64`, `-out:sym-x86_64.lib`, `-out:sym-ll.lib`, `-out:sym-imp.lib`, `-def:sym.def`; plus 16 more.

## Control Flow
The lit script has 48 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `split-file`, `llvm-mc`, `llvm-as`, `llvm-lib`, `lld-link`, `FileCheck`, `not`. The first pipeline starts with `split-file %s %t.dir && cd %t.dir`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `split-file`, `llvm-mc`, `llvm-as`, `llvm-lib`, `lld-link`, `FileCheck`, `not`. Target triples/machines observed: `aarch64-windows`, `arm64ec-windows`, `x86_64-windows`, `=`, `x86_64-unknown-windows-msvc19.33.0`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. Archive/import-library creation is part of the tested path. LLVM bitcode/object generation feeds LTO or machine-code linking. Hybrid ARM64/ARM64EC metadata, load configuration, and symbol naming are central integration surfaces.

## Risks
There are no inline FileCheck assertions in this file, so coverage depends on downstream tests using the fixture correctly. Architecture-specific encodings, thunk ranges, or machine-type flags make the test sensitive to target lowering details.

## Test/Build Signals
Source size: 109 lines. Inline test signals: 48 `RUN:` line(s) and 0 check line(s). The test primarily relies on successful command completion or external command output checks.
