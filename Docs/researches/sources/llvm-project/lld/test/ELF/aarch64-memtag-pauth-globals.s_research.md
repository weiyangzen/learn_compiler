# Research: sources/llvm-project/lld/test/ELF/aarch64-memtag-pauth-globals.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-memtag-pauth-globals.s` is an LLVM lld ELF lit test for AArch64 memtag and pointer-auth global relocation handling. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: # Verify that, when composing PAuth and Memtag ABIs, R_AARCH64_AUTH_RELATIVE; # relocations follow R_AARCH64_RELATIVE in emitting the (negated) original; # addend at the relocated target for tagged globals when not within the; # symbol's bounds.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `llvm-mc`, `ld.lld`, `not`, `llvm-readobj`, `FileCheck`, `llvm-readelf`.
- Relocation names asserted or emitted in the test include `R_AARCH64_AUTH_RELATIVE`, `R_AARCH64_RELATIVE`.
- Symbol fixtures include `foo` plus local labels used by the assembly body.
- FileCheck prefixes used for expected output include `RELA`, `DATA`, `RELA-LABEL`, `RELA-NEXT`, `DATA-LABEL`, `DATA-NEXT`.
- Topic-specific data includes `PAuth`, `memtag`, `RELATIVE`, `ABI` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- `llvm-mc`
- `ld.lld`
- `not`
- `llvm-readobj`
- `FileCheck`
- `llvm-readelf`
- lld ELF driver

## Integration Points

- AArch64 target backend relocation writer, thunk planner, PLT/GOT/TLS layout, and target-specific diagnostic code.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Object-format readers expose sections, notes, symbols, relocations, dynamic tags, and program headers used as assertions.

## Risks

- Relocation addends, overflow checks, sign extension, and page/low-bit splitting are sensitive to address-layout changes.
- Security-property note merging must keep feature bits, warnings, and generated landing pads consistent across regular and shared inputs.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 4 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
