# Research: sources/llvm-project/lld/test/ELF/aarch64-thunk-bti.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-thunk-bti.s` is an LLVM lld ELF lit test for AArch64 BTI-aware thunk generation. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: Test thunk generation when destination does not have a BTI compatible; landing pad. Linker must generate landing pad sections for thunks that use; indirect branches; Enable BTI.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `split-file`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Symbol fixtures include `_start`, `bti_c_target`, `bti_j_target`, `bti_jc_target`, `paciasp_target`, `pacibsp_target`, `fn1`, `fn2`, `fn3`, `fn4` plus local labels used by the assembly body.
- Section fixtures exercise `.note.gnu.property`, `.text.0`, `.text.1`, `.text.2`, `.text.3`, `.text.4`, `.long_calls`.
- `split-file` subfiles: `asm`, `lds`, `shared`.
- FileCheck prefixes used for expected output include `CHECK-PADS`, `CHECK-EXE`, `CHECK-PADS-LABEL`, `CHECK-PADS-NEXT`, `CHECK-LABEL`, `CHECK-NEXT`, `CHECK-EXE-LABEL`, `CHECK-EXE-NEXT`, `CHECK`.
- Topic-specific data includes `BTI`, `PAC`, `PLT`, `thunk`, `ADR` markers, relocation modifiers, note bits, or output labels.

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
- Contains 10 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
