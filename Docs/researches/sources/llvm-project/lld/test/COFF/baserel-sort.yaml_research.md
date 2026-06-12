# Research: sources/llvm-project/lld/test/COFF/baserel-sort.yaml

## Purpose
Checks ordering of base relocation entries in the generated image. The local signals point at base relocations. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
YAML object model keys include `header`, `Machine`, `Characteristics`, `sections`, `Alignment`, `SectionData`, `SizeOfRawData`, `Relocations`, `SymbolName`, `Type`, `symbols`, `Value`; plus 10 more. Named sections or records include `.text`, `.test`, `sym`. Important command-line surface includes `-o`, `-dll`, `-entry:sym`, `-machine:amd64`, `-out:%t.dll`, `-coff-basereloc`.

## Control Flow
The lit script has 3 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `yaml2obj`, `lld-link`, `FileCheck`, `llvm-readobj`, `cat`. The first pipeline starts with `yaml2obj %s -o %t.obj`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `yaml2obj`, `lld-link`, `FileCheck`, `llvm-readobj`, `cat`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. yaml2obj bridges declarative COFF object data into binary test inputs.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates.

## Test/Build Signals
Source size: 77 lines. Inline test signals: 3 `RUN:` line(s) and 13 check line(s). A representative assertion is `# CHECK: BaseReloc [`.
