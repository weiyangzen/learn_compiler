# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb_lines_2_relative.yaml

## Purpose
Provides codeview line-table object data for pdb source/line mapping coverage. The local signals point at PDB/CodeView debug data. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
YAML object model keys include `header`, `Machine`, `Characteristics`, `sections`, `Alignment`, `SectionData`, `SizeOfRawData`, `Subsections`, `Records`, `Compile3Sym`, `Flags`, `FrontendMajor`; plus 68 more. Named sections or records include `.text`, `.data`, `.bss`, `.drectve`, `bar`, `.llvm_addrsig`, `.file`. Important command-line surface includes `/github`, `-cc1`, `-triple`, `-emit-obj`, `-mrelax-all`, `-mincremental-linker-compatible`, `-disable-free`, `-main-file-name`, `-mrelocation-model`, `-pic-level`; plus 31 more.

## Control Flow
This file has no direct `RUN:` lines; it is a fixture whose behavior is exercised by parent lit tests after conversion or inclusion. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `FileCheck`, `cat`.

## Integration Points
Integrates as an `Inputs` fixture under the COFF test suite, so other lit tests are expected to convert or link it.

## Risks
Because this is an input fixture, breakage may surface only in tests that reference it rather than in this file directly. There are no inline FileCheck assertions in this file, so coverage depends on downstream tests using the fixture correctly. Debug-data tests can fail from record layout or path normalization changes even when linked code is otherwise valid.

## Test/Build Signals
Source size: 251 lines. Inline test signals: 0 `RUN:` line(s) and 0 check line(s). Build signal comes from parent tests that consume this fixture; this file alone is not self-executing under lit.
