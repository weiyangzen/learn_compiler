# Research: sources/llvm-project/lld/test/ELF/aarch64-movw-tprel.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-movw-tprel.s` is an LLVM lld ELF lit test for AArch64 TLS MOVW TPREL relocation encoding. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: # Test the local exec relocations that map to:; # R_AARCH64_TLSLE_MOVW_TPREL_G2; # R_AARCH64_TLSLE_MOVW_TPREL_G1; # R_AARCH64_TLSLE_MOVW_TPREL_G1_NC.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `llvm-readobj`.
- Relocation names asserted or emitted in the test include `R_AARCH64_TLSLE_MOVW_TPREL_G2`, `R_AARCH64_TLSLE_MOVW_TPREL_G1`, `R_AARCH64_TLSLE_MOVW_TPREL_G1_NC`, `R_AARCH64_TLSLE_MOVW_TPREL_G0`, `R_AARCH64_TLSLE_MOVW_TPREL_G0_NC`.
- Section fixtures exercise `.tbss`.
- FileCheck prefixes used for expected output include `CHECK-SYM`, `CHECK`, `CHECK-SYM-NEXT`, `CHECK-NEXT`.
- Topic-specific data includes `PAC`, `TLS`, `MOVW`, `PREL` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- `llvm-readobj`
- lld ELF driver
- ELF TLS layout and relaxation logic

## Integration Points

- AArch64 target backend relocation writer, thunk planner, PLT/GOT/TLS layout, and target-specific diagnostic code.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Object-format readers expose sections, notes, symbols, relocations, dynamic tags, and program headers used as assertions.
- Disassembly checks connect linker decisions to concrete instruction encodings and target addresses.

## Risks

- Relocation addends, overflow checks, sign extension, and page/low-bit splitting are sensitive to address-layout changes.
- TLS models couple code relaxation with GOT/TLSDESC entries, dynamic relocations, and TLS block alignment.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 4 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
