# Research: sources/llvm-project/lld/test/ELF/aarch64-thunk-align.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-thunk-align.s` is an LLVM lld ELF lit test for AArch64 thunk alignment. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: The AArch64AbsLongThunk requires 8-byte alignment just in case unaligned; accesses are disabled. This increases the thunk section alignment to 8,; and the alignment of the AArch64AbsLongThunk to 8. The short thunk form.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Symbol fixtures include `_start` plus local labels used by the assembly body.
- FileCheck prefixes used for expected output include `CHECK-LABEL`, `CHECK-NEXT`, `CHECK-EMPTY`, `CHECK-EMPY`.
- Topic-specific data includes `thunk` markers, relocation modifiers, note bits, or output labels.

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

- Thunk placement is affected by section ordering, alignment, branch ranges, PLT use, and multi-pass convergence.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 3 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
