# Research: sources/llvm-project/lld/test/ELF/arm-abs32-dyn.s

## Purpose

`sources/llvm-project/lld/test/ELF/arm-abs32-dyn.s` is an LLVM lld ELF lit test for ARM ABS32 dynamic relocation handling. It drives ARM ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: Creates a R_ARM_ABS32 relocation against foo and bar, bar has hidden; visibility so we expect a R_ARM_RELATIVE; R_ARM_TARGET1 to a non-preemptable symbol also creates an R_ARM_RELATIVE in.

## Important APIs and Data Structures

- Lit feature gates: `arm`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-readelf`.
- Relocation names asserted or emitted in the test include `R_ARM_ABS32`, `R_ARM_RELATIVE`, `R_ARM_TARGET1`.
- Symbol fixtures include `foo`, `bar` plus local labels used by the assembly body.
- FileCheck prefixes used for expected output include `HEX`, `CHECK`, `CHECK-NEXT`.
- Topic-specific data includes `ABS32`, `RELATIVE` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `arm`
- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `FileCheck`
- `llvm-readelf`
- lld ELF driver

## Integration Points

- ARM target backend branch relocation, interworking, attributes, mapping-symbol, and thunk-generation paths.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Object-format readers expose sections, notes, symbols, relocations, dynamic tags, and program headers used as assertions.

## Risks

- Relocation addends, overflow checks, sign extension, and page/low-bit splitting are sensitive to address-layout changes.

## Test and Build Signals

- Runs only when lit reports `arm` support.
- Contains 4 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
