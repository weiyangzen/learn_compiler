# Research: sources/llvm-project/lld/test/ELF/aarch64-long-thunk-converge.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-long-thunk-converge.s` is an LLVM lld ELF lit test for AArch64 long thunk convergence. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: This test shows that once a long-range thunk has been generated it; cannot be written as a short-range thunk. This prevents oscillations; In pass 0 bl foo requires a long-range thunk to reach foo. The thunk for; In pass 2 we expect the the long-range thunk to remain long.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `split-file`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Section fixtures exercise `.foo.1`, `.foo.2`, `.foo.3`, `.foo.4`, `.bar.1`, `.bar.2`.
- `split-file` subfiles: `a.t`, `a.s`.
- FileCheck prefixes used for expected output include `CHECK2`, `CHECK-LABEL`, `CHECK-NEXT`, `CHECK2-LABEL`, `CHECK2-NEXT`.
- Topic-specific data includes `PAC`, `thunk`, `ADR` markers, relocation modifiers, note bits, or output labels.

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

## Integration Points

- AArch64 target backend relocation writer, thunk planner, PLT/GOT/TLS layout, and target-specific diagnostic code.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Disassembly checks connect linker decisions to concrete instruction encodings and target addresses.

## Risks

- Thunk placement is affected by section ordering, alignment, branch ranges, PLT use, and multi-pass convergence.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 6 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
