# Research: sources/llvm-project/lld/test/ELF/aarch64-prel32.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-prel32.s` is an LLVM lld ELF lit test for AArch64 PREL32 PC-relative data relocations. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: Note: If this test fails, it probably happens because of; You may found the correct address in the aarch64_abs32.s test,.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`.
- Relocation names asserted or emitted in the test include `R_AARCH64_PREL32`.
- Symbol fixtures include `_start` plus local labels used by the assembly body.
- FileCheck prefixes used for expected output include `CHECK`, `LE`, `BE`, `202158`, `LE-NEXT`, `BE-NEXT`, `OVERFLOW1`, `OVERFLOW2`.
- Topic-specific data includes `PREL`, `ABS32` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Negative paths are wrapped in `not` and checked for exact diagnostics rather than producing a usable output file. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- `not`
- lld ELF driver

## Integration Points

- AArch64 target backend relocation writer, thunk planner, PLT/GOT/TLS layout, and target-specific diagnostic code.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Disassembly checks connect linker decisions to concrete instruction encodings and target addresses.

## Risks

- Relocation addends, overflow checks, sign extension, and page/low-bit splitting are sensitive to address-layout changes.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 9 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Expected-failure invocations must fail for the checked reason and avoid extra unchecked diagnostics.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
