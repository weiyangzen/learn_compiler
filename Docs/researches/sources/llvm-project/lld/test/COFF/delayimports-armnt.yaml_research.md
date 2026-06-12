# Research: sources/llvm-project/lld/test/COFF/delayimports-armnt.yaml

## Purpose
Tests delay-load import descriptor/table generation. The local signals point at ARMNT COFF; delay-loaded imports. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
YAML object model keys include `header`, `Machine`, `Characteristics`, `sections`, `Alignment`, `SectionData`, `Relocations`, `SymbolName`, `Type`, `symbols`, `Value`, `SectionNumber`; plus 9 more. Named sections or records include `library.dll`, `.text`, `__imp_function`, `.rdata`, `.data`, `mainCRTStartup`. Important command-line surface includes `-o`, `/subsystem:console`, `/entry:mainCRTStartup`, `/alternatename:__delayLoadHelper2=mainCRTStartup`, `/delayload:library.dll`, `/out:%t.exe`, `-coff-imports`, `-check-prefix`, `-coff-basereloc`, `-no-print-imm-hex`; plus 2 more.

## Control Flow
The lit script has 8 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `yaml2obj`, `lld-link`, `FileCheck`, `llvm-readobj`, `llvm-objdump`, `cat`. The first pipeline starts with `yaml2obj %s -o %t.obj`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `yaml2obj`, `lld-link`, `FileCheck`, `llvm-readobj`, `llvm-objdump`, `cat`. Referenced input fixtures: `%p/Inputs/library.lib`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. yaml2obj bridges declarative COFF object data into binary test inputs.

## Risks
There are no inline FileCheck assertions in this file, so coverage depends on downstream tests using the fixture correctly. Architecture-specific encodings, thunk ranges, or machine-type flags make the test sensitive to target lowering details. Import/export behavior depends on decoration, MinGW/MSVC mode, and archive extraction order.

## Test/Build Signals
Source size: 121 lines. Inline test signals: 8 `RUN:` line(s) and 0 check line(s). The test primarily relies on successful command completion or external command output checks.
