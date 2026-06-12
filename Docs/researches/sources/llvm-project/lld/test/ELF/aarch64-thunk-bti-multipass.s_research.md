# Research: sources/llvm-project/lld/test/ELF/aarch64-thunk-bti-multipass.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-thunk-bti-multipass.s` is an LLVM lld ELF lit test for AArch64 BTI thunk generation across multiple passes. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: Test that a thunk that at creation time does not need to use a BTI; compatible landing pad, but due to other thunk insertion ends up; out of short-branch range so a BTI thunk is required after all; Enable BTI.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `split-file`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Symbol fixtures include `_start`, `farcall`, `fn1`, `fn2`, `far` plus local labels used by the assembly body.
- Section fixtures exercise `.note.gnu.property`, `.text.0`, `.text.1`, `.text.2`, `.text.3`, `.text.far`.
- `split-file` subfiles: `asm`, `lds`.
- FileCheck prefixes used for expected output include `CHECK-LABEL`, `CHECK-NEXT`.
- Topic-specific data includes `BTI`, `PAC`, `thunk` markers, relocation modifiers, note bits, or output labels.

## Control Flow

The test first expands embedded `#---` fixtures with `split-file`, creating separate object, linker-script, version-script, or shared-library inputs. It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- `split-file`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- lld ELF driver
- GNU property note parsing/merging

## Integration Points

- AArch64 target backend relocation writer, thunk planner, PLT/GOT/TLS layout, and target-specific diagnostic code.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Disassembly checks connect linker decisions to concrete instruction encodings and target addresses.

## Risks

- Thunk placement is affected by section ordering, alignment, branch ranges, PLT use, and multi-pass convergence.
- Security-property note merging must keep feature bits, warnings, and generated landing pads consistent across regular and shared inputs.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 4 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
