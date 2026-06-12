# Research: sources/llvm-project/lld/test/ELF/mips-higher-highest.s

## Purpose

`sources/llvm-project/lld/test/ELF/mips-higher-highest.s` is an LLVM lld ELF lit regression test for high-part MIPS relocation composition on MIPS ELF. It assembles or links focused fixtures for target triples `mips64-unknown-linux` and verifies linked ELF output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Lit constraints: `REQUIRES: mips`.
- FileCheck prefixes: `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`.
- Relocation names under test: `R_MIPS_HIGHER`, `R_MIPS_HIGHEST`.
- Assembly/linker data structures include sections the default ELF sections and directives `global`.
- Named symbol fixtures include `__start`.
- Linker options exercised include `-r`, `-N`.

## Control Flow

The file contains 5 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-objdump`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `REQUIRES: mips`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- `lld ELF driver`
- `target triples `mips64-unknown-linux``

## Integration Points

- MIPS target-specific relocation evaluation, GOT/GP/TLS handling, PLT generation, ABI metadata, and microMIPS mode transitions where present.
- Relocation names in the checks tie the assembly fixture to concrete ELF relocation enums and target relocation handlers.

## Risks

- The fixture is intentionally narrow: it protects the observed high-part MIPS relocation composition contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Relocation assertions are sensitive to instruction encoding, addend pairing, sign extension, relaxation, and symbol visibility; small backend changes can shift bytes or relocation tables.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: mips`.
- Passing requires all 5 RUN line(s) to complete with the expected exit status and all 8 checked output line(s) to match.
- Relocation-table, dynamic-relocation, or encoded-instruction observations are the main build signal for target relocation correctness.
