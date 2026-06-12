# Research: sources/llvm-project/lld/test/ELF/aarch64-thunk-reuse2.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-thunk-reuse2.s` is an LLVM lld ELF lit test for AArch64 thunk reuse across another range pattern. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: # We create initial ThunkSection before the gap. Because the ThunkSection; # selection code isn't so precise, we may create an unused thunk there (0x10704); # In the next pass we will create a ThunkSection after the gap. There used to be; # a bug reusing the first ThunkSection (unreachable) due to the large r_addend.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Symbol fixtures include `_start` plus local labels used by the assembly body.
- Section fixtures exercise `.text._start`, `.text.gap`, `.text.high`.
- FileCheck prefixes used for expected output include `CHECK`, `CHECK-NEXT`, `CHECK-LABEL`.
- Topic-specific data includes `PAC`, `thunk`, `ADR` markers, relocation modifiers, note bits, or output labels.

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
