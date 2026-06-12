# Research: sources/llvm-project/lld/test/ELF/arm-blx.s

## Purpose

`sources/llvm-project/lld/test/ELF/arm-blx.s` is an LLVM lld ELF lit test for ARM BLX relocation handling. It drives ARM ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: Test BLX instruction is chosen for ARM BL/BLX instruction and Thumb callee.

## Important APIs and Data Structures

- Lit feature gates: `arm`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Symbol fixtures include `callee_low`, `callee_low2`, `callee_arm_low`, `_start`, `callee_high`, `callee_high2`, `callee_arm_high` plus local labels used by the assembly body.
- Section fixtures exercise `.callee_low`, `.callee_arm_low`, `.text`, `.callee_high`, `.callee_arm_high`.
- FileCheck prefixes used for expected output include `CHECK`, `CHECK-EMPTY`, `CHECK-NEXT`.
- Topic-specific data includes `ABI` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `arm`
- fixture `Inputs/far-arm-thumb-abs.s`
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

- The test is intentionally small, so it protects a narrow linker contract and may not cover neighboring encodings or all layout permutations.

## Test and Build Signals

- Runs only when lit reports `arm` support.
- Contains 11 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
