# Research: sources/llvm-project/lld/test/ELF/arm-be8-data-mapsym.s

## Purpose

`sources/llvm-project/lld/test/ELF/arm-be8-data-mapsym.s` is an LLVM lld ELF lit test for ARM BE8 data mapping symbol handling. It drives ARM ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: symbols in data sections not represented as an InputSection. SHF_MERGE sections; GNU assembler adds a mapping symbol for this SHF_MERGE data section.

## Important APIs and Data Structures

- Lit feature gates: `arm`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- Section fixtures exercise `.merge`.
- FileCheck prefixes used for expected output include `CHECK`, `CHECK-NEXT`.
- Topic-specific data includes `ABI` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `arm`
- `llvm-mc`
- `ld.lld`
- `llvm-readelf`
- `FileCheck`
- lld ELF driver

## Integration Points

- ARM target backend branch relocation, interworking, attributes, mapping-symbol, and thunk-generation paths.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Object-format readers expose sections, notes, symbols, relocations, dynamic tags, and program headers used as assertions.

## Risks

- The test is intentionally small, so it protects a narrow linker contract and may not cover neighboring encodings or all layout permutations.

## Test and Build Signals

- Runs only when lit reports `arm` support.
- Contains 3 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
