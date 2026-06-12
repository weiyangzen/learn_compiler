# Research: sources/llvm-project/lld/test/COFF/arm64ec-x86-sec.yaml

## Purpose
Tests arm64ec hybrid abi linking, exports, load config, thunks, and name rules. The local signals point at ARM64EC hybrid ABI; ARM64 PE/COFF; targets arm64ec-windows. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
YAML object model keys include `header`, `Machine`, `Characteristics`, `sections`, `Alignment`, `SectionData`, `SizeOfRawData`, `Relocations`, `SymbolName`, `Type`, `symbols`, `Value`; plus 4 more. Named sections or records include `.text`, `func`. Important command-line surface includes `-o`, `-filetype`, `-triple`, `-machine:arm64ec`, `-dll`, `-noentry`, `-out:%t.dll`, `-d`.

## Control Flow
The lit script has 4 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `yaml2obj`, `lld-link`, `FileCheck`, `llvm-objdump`, `cat`. The first pipeline starts with `yaml2obj %s -o %t.obj`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `yaml2obj`, `lld-link`, `FileCheck`, `llvm-objdump`, `cat`. Referenced input fixtures: `%S/Inputs/loadconfig-arm64ec.s`. Target triples/machines observed: `arm64ec-windows`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. yaml2obj bridges declarative COFF object data into binary test inputs. Hybrid ARM64/ARM64EC metadata, load configuration, and symbol naming are central integration surfaces.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates. Architecture-specific encodings, thunk ranges, or machine-type flags make the test sensitive to target lowering details.

## Test/Build Signals
Source size: 43 lines. Inline test signals: 4 `RUN:` line(s) and 9 check line(s). A representative assertion is `# CHECK: Disassembly of section .text:`.
