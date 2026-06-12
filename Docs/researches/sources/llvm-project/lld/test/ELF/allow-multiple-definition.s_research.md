# Research: sources/llvm-project/lld/test/ELF/allow-multiple-definition.s

## Purpose

`sources/llvm-project/lld/test/ELF/allow-multiple-definition.s` is an LLVM lld ELF lit test for multiple-definition linker option behavior. It drives x86-64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: Tests below checks that order of files in command line; affects on what symbol will be used; meet symbol should be used.

## Important APIs and Data Structures

- Lit feature gates: `x86`.
- Command surface: `llvm-mc`, `ld.lld`, `not`, `llvm-objdump`, `FileCheck`.
- Symbol fixtures include `_bar`, `_start` plus local labels used by the assembly body.
- FileCheck prefixes used for expected output include `REVERT`, `WARN`, `CHECK`, `CHECK-NEXT`, `REVERT-NEXT`.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Negative paths are wrapped in `not` and checked for exact diagnostics rather than producing a usable output file. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `x86`
- fixture `Inputs/allow-multiple-definition.s`
- `llvm-mc`
- `ld.lld`
- `not`
- `llvm-objdump`
- `FileCheck`
- lld ELF driver

## Integration Points

- Generic ELF symbol resolution, visibility, undefined-symbol policy, dynamic relocation application, and command-line option handling.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Disassembly checks connect linker decisions to concrete instruction encodings and target addresses.

## Risks

- The test is intentionally small, so it protects a narrow linker contract and may not cover neighboring encodings or all layout permutations.

## Test and Build Signals

- Runs only when lit reports `x86` support.
- Contains 13 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Expected-failure invocations must fail for the checked reason and avoid extra unchecked diagnostics.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
