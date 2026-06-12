# Research: sources/llvm-project/lld/test/ELF/ppc32-reloc-addr.s

## Purpose

`sources/llvm-project/lld/test/ELF/ppc32-reloc-addr.s` is an LLVM lld ELF lit regression test for PowerPC address relocation calculation on PowerPC32 ELF. It assembles or links focused fixtures for target triples `powerpc` and verifies linked ELF output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Lit constraints: `REQUIRES: ppc`.
- FileCheck prefixes: `CHECK-LABEL`, `CHECK`, `HEX-LABEL`, `HEX-NEXT`.
- Relocation names under test: `R_PPC_ADDR16_HA`, `R_PPC_ADDR16_HI`, `R_PPC_ADDR16_LO`, `R_PPC_ADDR24`, `R_PPC_ADDR32`.
- Assembly/linker data structures include sections the default ELF sections and directives `section`, `long`.
- Linker options exercised include `-r`, `-N`.

## Control Flow

The file contains 4 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-objdump`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `REQUIRES: ppc`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- `lld ELF driver`
- `target triples `powerpc``

## Integration Points

- PowerPC ELF target writer behavior for branch stubs, TLS models, GOT/PLT relocations, copy relocations, and ifunc handling depending on the fixture.
- Relocation names in the checks tie the assembly fixture to concrete ELF relocation enums and target relocation handlers.

## Risks

- The fixture is intentionally narrow: it protects the observed PowerPC address relocation calculation contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Relocation assertions are sensitive to instruction encoding, addend pairing, sign extension, relaxation, and symbol visibility; small backend changes can shift bytes or relocation tables.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: ppc`.
- Passing requires all 4 RUN line(s) to complete with the expected exit status and all 11 checked output line(s) to match.
- Relocation-table, dynamic-relocation, or encoded-instruction observations are the main build signal for target relocation correctness.
