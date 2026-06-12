# Research: sources/llvm-project/lld/test/ELF/mips-pc-relocs.s

## Purpose

`sources/llvm-project/lld/test/ELF/mips-pc-relocs.s` is an LLVM lld ELF lit regression test for PC-relative relocation handling on MIPS ELF. It assembles or links focused fixtures for target triples `mips-unknown-linux` and verifies linked ELF output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Lit constraints: `REQUIRES: mips`.
- FileCheck prefixes: `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`.
- Relocation names under test: `R_MIPS_PC19_S2`, `R_MIPS_PC16`, `R_MIPS_PC21_S2`, `R_MIPS_PC26_S2`, `R_MIPS_PCHI16`, `R_MIPS_PCLO16`, `R_MIPS_PC32`.
- Assembly/linker data structures include sections `.text`, `.data` and directives `text`, `globl`, `data`, `word`.
- Named symbol fixtures include `__start`.
- Linker options exercised include `-r`, `-N`.

## Control Flow

The file contains 11 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-objdump`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `REQUIRES: mips`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- `lld ELF driver`
- `target triples `mips-unknown-linux``

## Integration Points

- MIPS target-specific relocation evaluation, GOT/GP/TLS handling, PLT generation, ABI metadata, and microMIPS mode transitions where present.
- Relocation names in the checks tie the assembly fixture to concrete ELF relocation enums and target relocation handlers.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.

## Risks

- The fixture is intentionally narrow: it protects the observed PC-relative relocation handling contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Relocation assertions are sensitive to instruction encoding, addend pairing, sign extension, relaxation, and symbol visibility; small backend changes can shift bytes or relocation tables.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: mips`.
- Passing requires all 11 RUN line(s) to complete with the expected exit status and all 16 checked output line(s) to match.
- Relocation-table, dynamic-relocation, or encoded-instruction observations are the main build signal for target relocation correctness.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
