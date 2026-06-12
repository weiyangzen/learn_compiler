# Research: sources/llvm-project/lld/test/ELF/apply-dynamic-relocs.s

## Purpose

`sources/llvm-project/lld/test/ELF/apply-dynamic-relocs.s` is an LLVM lld ELF lit test for application of dynamic relocations into output contents. It drives x86-64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: # On RELA targets, --apply-dynamic-relocs writes addends to the relocated positions.

## Important APIs and Data Structures

- Lit feature gates: `x86`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- Relocation names asserted or emitted in the test include `R_X86_64_RELATIVE`.
- FileCheck prefixes used for expected output include `CHECK`, `APPLY-NEXT`, `NOAPPLY-NEXT`, `CHECK-NEXT`.
- Topic-specific data includes `GOT`, `RELATIVE` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `x86`
- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `FileCheck`
- lld ELF driver

## Integration Points

- Generic ELF symbol resolution, visibility, undefined-symbol policy, dynamic relocation application, and command-line option handling.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Object-format readers expose sections, notes, symbols, relocations, dynamic tags, and program headers used as assertions.

## Risks

- Relocation addends, overflow checks, sign extension, and page/low-bit splitting are sensitive to address-layout changes.

## Test and Build Signals

- Runs only when lit reports `x86` support.
- Contains 7 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
