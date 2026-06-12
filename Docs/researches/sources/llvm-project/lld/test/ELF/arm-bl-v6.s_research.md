# Research: sources/llvm-project/lld/test/ELF/arm-bl-v6.s

## Purpose

`sources/llvm-project/lld/test/ELF/arm-bl-v6.s` is an LLVM lld ELF lit test for ARMv6 branch/link thunk behavior. It drives ARM ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: On Arm v6 the range of a Thumb BL instruction is only 4 megabytes as the; extended range encoding is not supported. The following example has a Thumb; BL that is out of range on ARM v6 and requires a range extension thunk; As v6 does not support MOVT or MOVW instructions the Thunk must not.

## Important APIs and Data Structures

- Lit feature gates: `arm`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Symbol fixtures include `_start`, `thumbfunc`, `farthumbfunc` plus local labels used by the assembly body.
- Section fixtures exercise `.text.2`, `.text.3`, `.text.4`, `.text.5`, `.text.6`.
- FileCheck prefixes used for expected output include `CHECK-ARM1`, `CHECK-THUMB1`, `CHECK-ARM2`, `CHECK-THUMB2`, `CHECK-ARM2-EB`, `CHECK-NOT`, `CHECK-ARM1-EMPTY`, `CHECK-ARM1-NEXT`, `CHECK-THUMB1-NEXT`, `CHECK-ARM2-NEXT`.
- Topic-specific data includes `PAC`, `thunk`, `MOVW`, `ABI` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `arm`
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
- Contains 17 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
