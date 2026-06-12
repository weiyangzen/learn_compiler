# Research: sources/llvm-project/lld/test/COFF/arm64x-ctors-sec.s

## Purpose
Tests arm64x hybrid image behavior across arm64 and arm64ec inputs. The local signals point at ARM64X hybrid images; ARM64 PE/COFF; targets aarch64-windows, arm64ec-windows, x86_64-windows. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include no exported symbols detected by the local scan. Sections touched include `.ctors.1`, `.ctors.3`, `.dtors.1`, `.dtors.3`, `.ctors.2`, `.dtors.2`, `.test`, `.rdata`. Important command-line surface includes `-filetype`, `-triple`, `-o`, `-out:out.dll`, `-machine:arm64x`, `-lldmingw`, `-dll`, `-noentry`, `-hex-dump`, `-out:out2.dll`; plus 3 more.

## Control Flow
The lit script has 19 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `split-file`, `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`. The first pipeline starts with `split-file %s %t.dir && cd %t.dir`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `split-file`, `llvm-mc`, `lld-link`, `FileCheck`, `llvm-readobj`. Target triples/machines observed: `aarch64-windows`, `arm64ec-windows`, `x86_64-windows`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. Hybrid ARM64/ARM64EC metadata, load configuration, and symbol naming are central integration surfaces.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates. Architecture-specific encodings, thunk ranges, or machine-type flags make the test sensitive to target lowering details.

## Test/Build Signals
Source size: 80 lines. Inline test signals: 19 `RUN:` line(s) and 14 check line(s). A representative assertion is `// CHECK: Hex dump of section '.rdata':`.
