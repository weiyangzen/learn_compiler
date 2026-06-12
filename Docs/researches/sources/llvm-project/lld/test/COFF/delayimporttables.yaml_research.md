# Research: sources/llvm-project/lld/test/COFF/delayimporttables.yaml

## Purpose
Tests delay-load import descriptor/table generation. The local signals point at delay-loaded imports. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
YAML object model keys include `header`, `Machine`, `Characteristics`, `sections`, `Alignment`, `SectionData`, `Relocations`, `SymbolName`, `Type`, `symbols`, `Value`, `SectionNumber`; plus 9 more. Named sections or records include `delayimporttables-dll1.dll`, `delayimporttables-dll2.dll`, `.drectve`, `__imp_one`, `__imp_two`, `__imp_left`, `__imp_right`, `main`; plus 1 more. Important command-line surface includes `-o`, `-p`, `/nodefaultlib`, `/entry:DllMain`, `/out:%t.dir/delayimporttables-dll1.dll`, `/dll`, `/implib:%t-dll1.lib`, `/out:%t.dir/delayimporttables-dll2.dll`, `/implib:%t-dll2.lib`, `/entry:main`; plus 4 more.

## Control Flow
The lit script has 8 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `yaml2obj`, `lld-link`, `FileCheck`, `llvm-readobj`, `cat`. The first pipeline starts with `yaml2obj %p/Inputs/delayimporttables-dll1.yaml -o %t1.obj`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `yaml2obj`, `lld-link`, `FileCheck`, `llvm-readobj`, `cat`. Referenced input fixtures: `%p/Inputs/delayimporttables-dll1.yaml`, `%p/Inputs/delayimporttables-dll2.yaml`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. yaml2obj bridges declarative COFF object data into binary test inputs.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates. Import/export behavior depends on decoration, MinGW/MSVC mode, and archive extraction order.

## Test/Build Signals
Source size: 123 lines. Inline test signals: 8 `RUN:` line(s) and 37 check line(s). A representative assertion is `# CHECK: Format: COFF-x86-64`.
