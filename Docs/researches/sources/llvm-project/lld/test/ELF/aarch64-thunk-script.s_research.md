# Research: sources/llvm-project/lld/test/ELF/aarch64-thunk-script.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-thunk-script.s` is an LLVM lld ELF lit test for AArch64 thunk placement with linker scripts. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: Check that we have the out of branch range calculation right. The immediate; Need thunk to high_target@plt; Need thunk to .text_high+4; No Thunk needed as we are within signed immediate range.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `split-file`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `llvm-nm`.
- Symbol fixtures include `_start`, `high_target` plus local labels used by the assembly body.
- Section fixtures exercise `.text_low`, `.text_high`.
- `split-file` subfiles: `asm`, `lds`.
- FileCheck prefixes used for expected output include `NM`, `CHECK`, `CHECK-EMPTY`, `CHECK-NEXT`, `NM-NEXT`.
- Topic-specific data includes `PLT`, `thunk` markers, relocation modifiers, note bits, or output labels.

## Control Flow

The test first expands embedded `#---` fixtures with `split-file`, creating separate object, linker-script, version-script, or shared-library inputs. It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- `split-file`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- `llvm-nm`
- lld ELF driver

## Integration Points

- AArch64 target backend relocation writer, thunk planner, PLT/GOT/TLS layout, and target-specific diagnostic code.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Disassembly checks connect linker decisions to concrete instruction encodings and target addresses.

## Risks

- Thunk placement is affected by section ordering, alignment, branch ranges, PLT use, and multi-pass convergence.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 5 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
- `llvm-nm` checks symbol export/locality side effects.
