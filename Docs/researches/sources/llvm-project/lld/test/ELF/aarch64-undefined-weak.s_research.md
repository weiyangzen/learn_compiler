# Research: sources/llvm-project/lld/test/ELF/aarch64-undefined-weak.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-undefined-weak.s` is an LLVM lld ELF lit test for AArch64 undefined weak symbol handling. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: Check that the ARM 64-bit ABI rules for undefined weak symbols are applied; Branch instructions are resolved to the next instruction. Undefined; Symbols in relative are resolved to the place so S - P + A = A; We place the image-base at 0x10000000 to test that a range extensions thunk.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Relocation names asserted or emitted in the test include `R_AARCH64_JUMP26`, `R_AARCH64_CALL26`, `R_AARCH64_CONDBR19`, `R_AARCH64_TSTBR14`, `R_AARCH64_ADR_PREL_LO21`, `R_AARCH64_ADR_PREL_PG_HI21`, `R_AARCH64_LD_PREL_LO19`, `R_AARCH64_PREL32`, `R_AARCH64_PREL64`, `R_AARCH64_PREL16`.
- Symbol fixtures include `target`, `undefweak2`, `_start` plus local labels used by the assembly body.
- FileCheck prefixes used for expected output include `CHECK`, `CHECK-EMPTY`, `CHECK-NEXT`, `CHECK-LABEL`.
- Topic-specific data includes `PLT`, `thunk`, `ADR`, `PREL`, `JUMP26`, `TSTBR14`, `RELATIVE`, `ABI` markers, relocation modifiers, note bits, or output labels.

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
- Contains 3 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
