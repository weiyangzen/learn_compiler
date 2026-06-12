# Research: sources/llvm-project/lld/test/COFF/arm64-magic.yaml

## Purpose
Checks arm64 pe header machine and file-header magic emitted by lld-link. The local signals point at ARM64 PE/COFF. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
YAML object model keys include `header`, `Machine`, `Characteristics`, `sections`, `Alignment`, `SectionData`, `symbols`, `Value`, `SectionNumber`, `SimpleType`, `ComplexType`, `StorageClass`; plus 6 more. Named sections or records include `.text`, `mainCRTStartup`. Important command-line surface includes `-o`, `/out:%t.exe`, `/entry:mainCRTStartup`, `/subsystem:console`, `-file-headers`.

## Control Flow
The lit script has 3 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `yaml2obj`, `lld-link`, `FileCheck`, `llvm-readobj`, `cat`. The first pipeline starts with `yaml2obj %s -o %t.obj`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `yaml2obj`, `lld-link`, `FileCheck`, `llvm-readobj`, `cat`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. yaml2obj bridges declarative COFF object data into binary test inputs.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates. Architecture-specific encodings, thunk ranges, or machine-type flags make the test sensitive to target lowering details.

## Test/Build Signals
Source size: 46 lines. Inline test signals: 3 `RUN:` line(s) and 12 check line(s). A representative assertion is `# CHECK: Format: COFF-ARM64`.
