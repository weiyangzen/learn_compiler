# Research: sources/llvm-project/lld/test/ELF/aarch64-ifunc-bti.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-ifunc-bti.s` is an LLVM lld ELF lit test for AArch64 IFUNC handling with BTI-enabled PLT entries. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: When the address of an ifunc is taken using a non-got reference which clang; can do, LLD exports a canonical PLT entry that may have its address taken so; we must use bti c; # The address of ifunc1@plt does not escape so it does not need `bti c`,.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Symbol fixtures include `ifunc1`, `ifunc2`, `func1`, `_start` plus local labels used by the assembly body.
- Section fixtures exercise `.note.gnu.property`.
- FileCheck prefixes used for expected output include `SHARED`, `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`, `SHARED-NEXT`.
- Topic-specific data includes `BTI`, `IFUNC`, `GOT`, `PLT`, `ADR` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- fixture `Inputs/aarch64-addrifunc.s`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- lld ELF driver
- GNU property note parsing/merging
- GNU IFUNC/IPLT/IRELATIVE machinery

## Integration Points

- AArch64 target backend relocation writer, thunk planner, PLT/GOT/TLS layout, and target-specific diagnostic code.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Disassembly checks connect linker decisions to concrete instruction encodings and target addresses.

## Risks

- Security-property note merging must keep feature bits, warnings, and generated landing pads consistent across regular and shared inputs.
- IFUNCs require special PLT/IPLT and dynamic relocation handling; incorrect symbol visibility can change relocation type or resolver address.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 7 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
