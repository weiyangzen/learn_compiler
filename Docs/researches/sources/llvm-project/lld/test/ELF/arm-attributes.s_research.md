# Research: sources/llvm-project/lld/test/ELF/arm-attributes.s

## Purpose

`sources/llvm-project/lld/test/ELF/arm-attributes.s` is an LLVM lld ELF lit test for ARM .ARM.attributes merge behavior. It drives ARM ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: Check that we retain only 1 SHT_ARM_ATTRIBUTES section. At present we do not; try and merge or use the contents of SHT_ARM_ATTRIBUTES sections. We just.

## Important APIs and Data Structures

- Lit feature gates: `arm`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- Symbol fixtures include `_start`, `func` plus local labels used by the assembly body.
- FileCheck prefixes used for expected output include `CHECK`, `CHECK-NEXT`.
- Topic-specific data includes `GOT`, `RELATIVE`, `ABI` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `arm`
- fixture `Inputs/arm-attributes1.s`
- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `FileCheck`
- lld ELF driver
- ARM attributes parser and merger

## Integration Points

- ARM target backend branch relocation, interworking, attributes, mapping-symbol, and thunk-generation paths.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Object-format readers expose sections, notes, symbols, relocations, dynamic tags, and program headers used as assertions.

## Risks

- The test is intentionally small, so it protects a narrow linker contract and may not cover neighboring encodings or all layout permutations.

## Test and Build Signals

- Runs only when lit reports `arm` support.
- Contains 8 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
