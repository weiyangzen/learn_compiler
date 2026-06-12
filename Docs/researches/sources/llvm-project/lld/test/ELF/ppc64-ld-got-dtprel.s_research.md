# Research: sources/llvm-project/lld/test/ELF/ppc64-ld-got-dtprel.s

## Purpose

`sources/llvm-project/lld/test/ELF/ppc64-ld-got-dtprel.s` is an LLVM lld ELF lit regression test for global offset table layout, 64-bit PC-relative relocation handling, TLS DTP-relative relocation handling on PowerPC64 ELF. It assembles or links focused fixtures for target triples `powerpc64le`, `powerpc64` and verifies shared-object output, relocatable output with FileCheck assertions. It also records expected diagnostics for invalid or boundary-case inputs.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`, `not`.
- Lit constraints: `REQUIRES: ppc`.
- FileCheck prefixes: `RELOCS`, `RELOCS-NEXT`, `CHECK`, `CHECK-NEXT`.
- Relocation names under test: `R_PPC64_GOT_DTPREL16`, `R_PPC64_GOT_DTPREL16_HA`, `R_PPC64_GOT_DTPREL16_LO_DS`, `R_PPC64_GOT_DTPREL16_HI`, `R_PPC64_GOT_DTPREL16_DS`.
- Assembly/linker data structures include sections `.rela.text`, `.got`, `.tbss` and directives `section`, `p2align`, `long`.
- Linker options exercised include `-shared`, `-r`, `-N`.

## Control Flow

The file contains 12 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-readobj`, `llvm-objdump`; matches stable textual observations through FileCheck prefixes; uses `not` or checked stderr paths for expected failures.

## Dependencies

- `REQUIRES: ppc`
- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `llvm-objdump`
- `FileCheck`
- `not`
- `lld ELF driver`
- `target triples `powerpc64le`, `powerpc64``

## Integration Points

- PowerPC64 target writer behavior for TOC, stubs, TLS, local entry, branch reach, PLT/GOT, and ABI metadata depending on the fixture.
- Relocation names in the checks tie the assembly fixture to concrete ELF relocation enums and target relocation handlers.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.
- Negative checks integrate command-line diagnostics with lit so failures remain part of the public compatibility contract.

## Risks

- The fixture is intentionally narrow: it protects the observed global offset table layout, 64-bit PC-relative relocation handling, TLS DTP-relative relocation handling contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Relocation assertions are sensitive to instruction encoding, addend pairing, sign extension, relaxation, and symbol visibility; small backend changes can shift bytes or relocation tables.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.
- Diagnostic tests must distinguish the intended error from earlier parser, assembler, or missing-tool failures.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: ppc`.
- Passing requires all 12 RUN line(s) to complete with the expected exit status and all 11 checked output line(s) to match.
- Expected-failure commands must fail for the checked reason; an unexpected successful link or different diagnostic is a regression signal.
- Relocation-table, dynamic-relocation, or encoded-instruction observations are the main build signal for target relocation correctness.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
