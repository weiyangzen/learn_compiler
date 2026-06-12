# Research: sources/llvm-project/lld/test/ELF/non-abs-reloc.s

## Purpose

`sources/llvm-project/lld/test/ELF/non-abs-reloc.s` is an LLVM lld ELF lit regression test for non-absolute relocation diagnostics on generic ELF. It assembles or links focused fixtures for target triples `i386`, `x86_64` and verifies relocatable output with FileCheck assertions. It also records expected diagnostics for invalid or boundary-case inputs.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `split-file`.
- FileCheck prefixes: default checks only.
- Relocation names under test: `R_386_PC32`, `R_X86_64_PC32`, `R_386_GOTOFF`.
- Assembly/linker data structures include sections `.debug_random` and directives `nonalloc`, `globl`, `L0`, `type`, `set`, `section`, `byte`, `long`, `ifdef`, `endif`.
- Named symbol fixtures include `_start`, `ifunc`.
- Linker options exercised include `-r`, `-T`, `-N`.

## Control Flow

The file contains 0 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test splits embedded auxiliary inputs; assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-objdump`; matches stable textual observations through FileCheck prefixes; uses `not` or checked stderr paths for expected failures.

## Dependencies

- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- `split-file`
- `lld ELF driver`
- `target triples `i386`, `x86_64``

## Integration Points

- Generic lld ELF script parsing, layout, dynamic relocation, note, symbol, program-header, and diagnostic paths depending on the fixture.
- Relocation names in the checks tie the assembly fixture to concrete ELF relocation enums and target relocation handlers.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.
- Negative checks integrate command-line diagnostics with lit so failures remain part of the public compatibility contract.

## Risks

- The fixture is intentionally narrow: it protects the observed non-absolute relocation diagnostics contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Relocation assertions are sensitive to instruction encoding, addend pairing, sign extension, relaxation, and symbol visibility; small backend changes can shift bytes or relocation tables.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.
- Diagnostic tests must distinguish the intended error from earlier parser, assembler, or missing-tool failures.

## Test and Build Signals

- Passing requires all 0 RUN line(s) to complete with the expected exit status and all 0 checked output line(s) to match.
- Expected-failure commands must fail for the checked reason; an unexpected successful link or different diagnostic is a regression signal.
- Relocation-table, dynamic-relocation, or encoded-instruction observations are the main build signal for target relocation correctness.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
