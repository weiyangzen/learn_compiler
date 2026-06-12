# Research: sources/llvm-project/lld/test/ELF/arm-branch-undef-weak-plt-thunk.s

## Purpose

`sources/llvm-project/lld/test/ELF/arm-branch-undef-weak-plt-thunk.s` is an LLVM lld ELF lit test for ARM undefined weak branch thunks through PLT. It drives ARM ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: When we are dynamic linking, undefined weak references have a PLT entry so; we must create a thunk for the branch to the PLT entry; Create 32 Mb gap between the call to the weak reference and the PLT so that; the b and bl need a range-extension thunk.

## Important APIs and Data Structures

- Lit feature gates: `arm`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Symbol fixtures include `bar2`, `undefined_weak_we_expect_a_plt_entry_for`, `_start` plus local labels used by the assembly body.
- Section fixtures exercise `.text.1`.
- FileCheck prefixes used for expected output include `CHECK`, `CHECK-EMPTY`, `CHECK-NEXT`.
- Topic-specific data includes `PAC`, `PLT`, `thunk`, `MOVW`, `ABI` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `arm`
- fixture `Inputs/arm-shared.s`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- lld ELF driver

## Integration Points

- ARM target backend branch relocation, interworking, attributes, mapping-symbol, and thunk-generation paths.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Disassembly checks connect linker decisions to concrete instruction encodings and target addresses.

## Risks

- Thunk placement is affected by section ordering, alignment, branch ranges, PLT use, and multi-pass convergence.

## Test and Build Signals

- Runs only when lit reports `arm` support.
- Contains 5 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
