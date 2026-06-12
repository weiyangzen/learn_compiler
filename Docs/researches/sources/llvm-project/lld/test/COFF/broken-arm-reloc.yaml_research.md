# Research: sources/llvm-project/lld/test/COFF/broken-arm-reloc.yaml

## Purpose
Checks diagnostics for malformed arm relocation instruction patterns. The local signals point at general COFF linker behavior. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
YAML object model keys include `header`, `Machine`, `Characteristics`, `sections`, `Alignment`, `SectionData`, `Relocations`, `SymbolName`, `Type`, `symbols`, `Value`, `SectionNumber`; plus 9 more. Named sections or records include `.text`, `variable`, `.data`, `.bss`, `main`. Important command-line surface includes `-o`, `-out:%t.exe`, `-entry:main`.

## Control Flow
The lit script has 2 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `yaml2obj`, `lld-link`, `FileCheck`, `not`, `cat`. The first pipeline starts with `yaml2obj %s -o %t.obj`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `yaml2obj`, `lld-link`, `FileCheck`, `not`, `cat`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. yaml2obj bridges declarative COFF object data into binary test inputs.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates.

## Test/Build Signals
Source size: 92 lines. Inline test signals: 2 `RUN:` line(s) and 1 check line(s). A representative assertion is `# CHECK: error: unexpected instruction in MOVT instruction in MOV32T relocation`.
