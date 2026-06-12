# Research: sources/llvm-project/lld/test/ELF/aarch64-relocs.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-relocs.s` is an LLVM lld ELF lit test for AArch64 relocation encoding coverage. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Relocation names asserted or emitted in the test include `R_AARCH64_ADR_PREL_LO21`, `R_AARCH64_ADR_PREL_PG_HI21`, `R_AARCH64_ADD_ABS_LO12_NC`, `R_AARCH64_LDST64_ABS_LO12_NC`, `R_AARCH64_CALL26`, `R_AARCH64_LDST32_ABS_LO12_NC`, `R_AARCH64_LDST8_ABS_LO12_NC`, `R_AARCH64_LDST128_ABS_LO12_NC`, `R_AARCH64_LDST16_ABS_LO12_NC`, `R_AARCH64_MOVW_UABS`.
- Symbol fixtures include `_start` plus local labels used by the assembly body.
- Section fixtures exercise `.R_AARCH64_ADR_PREL_LO21`, `.R_AARCH64_ADR_PREL_PG_HI21`, `.R_AARCH64_ADD_ABS_LO12_NC`, `.R_AARCH64_LDST64_ABS_LO12_NC`, `.SUB`, `.R_AARCH64_CALL26`, `.R_AARCH64_LDST32_ABS_LO12_NC`, `.R_AARCH64_LDST8_ABS_LO12_NC`.
- FileCheck prefixes used for expected output include `CHECK`, `CHECK-EMPTY`, `CHECK-NEXT`.
- Topic-specific data includes `ADR`, `MOVW`, `PREL` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- lld ELF driver

## Integration Points

- AArch64 target backend relocation writer, thunk planner, PLT/GOT/TLS layout, and target-specific diagnostic code.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Disassembly checks connect linker decisions to concrete instruction encodings and target addresses.

## Risks

- Relocation addends, overflow checks, sign extension, and page/low-bit splitting are sensitive to address-layout changes.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 4 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
