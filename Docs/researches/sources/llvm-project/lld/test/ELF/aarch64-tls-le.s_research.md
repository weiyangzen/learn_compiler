# Research: sources/llvm-project/lld/test/ELF/aarch64-tls-le.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-tls-le.s` is an LLVM lld ELF lit test for AArch64 TLS local-exec relocations. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: Local-Dynamic to Local-Exec relax creates no; # Reject local-exec TLS relocations for -shared; TCB size = 0x16 and foo is first element from TLS register.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `llvm-readobj`, `not`.
- Relocation names asserted or emitted in the test include `R_AARCH64_TLSLE_ADD_TPREL_HI12`, `R_AARCH64_TLSLE_ADD_TPREL_LO12_NC`.
- Symbol fixtures include `_start`, `v1`, `v2` plus local labels used by the assembly body.
- Section fixtures exercise `.tbss`.
- FileCheck prefixes used for expected output include `RELOC`, `RELOC-NEXT`, `ERR`, `CHECK`, `CHECK-NEXT`.
- Topic-specific data includes `PAC`, `TLS`, `PREL` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Negative paths are wrapped in `not` and checked for exact diagnostics rather than producing a usable output file. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- `llvm-readobj`
- `not`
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
- Contains 5 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Expected-failure invocations must fail for the checked reason and avoid extra unchecked diagnostics.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
