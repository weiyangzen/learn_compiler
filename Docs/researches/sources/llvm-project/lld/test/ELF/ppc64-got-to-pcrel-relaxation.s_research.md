# Research: sources/llvm-project/lld/test/ELF/ppc64-got-to-pcrel-relaxation.s

## Purpose

`sources/llvm-project/lld/test/ELF/ppc64-got-to-pcrel-relaxation.s` is an LLVM lld ELF lit regression test for global offset table layout, 64-bit PC-relative relocation handling, PC-relative GOT relaxation on PowerPC64 ELF. It assembles or links focused fixtures for target triples `powerpc64le`, `powerpc64` and verifies shared-object output with FileCheck assertions. It also records expected diagnostics for invalid or boundary-case inputs.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`.
- Lit constraints: `REQUIRES: ppc`.
- FileCheck prefixes: `CHECK-S-LABEL`, `CHECK-S-NEXT`, `CHECK-D-LABEL`, `CHECK-D-NEXT`.
- Relocation names under test: `R_PPC64_PCREL_OPT`.
- Assembly/linker data structures include sections the default ELF sections and directives `Lpcrel1`, `reloc`, `Lpcrel2`, `Lpcrel3`, `Lpcrel4`, `Lpcrel5`, `Lpcrel6`, `Lpcrel7`, `Lpcrel8`, `Lpcrel9`, `Lpcrel10`, `Lpcrel11`, `Lpcrel12`, `Lpcrel13`.
- Named symbol fixtures include `Arr`.
- Linker options exercised include `-shared`, `-r`, `-N`.

## Control Flow

The file contains 18 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-objdump`; matches stable textual observations through FileCheck prefixes; uses `not` or checked stderr paths for expected failures.

## Dependencies

- `REQUIRES: ppc`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- `not`
- `lld ELF driver`
- `target triples `powerpc64le`, `powerpc64``

## Integration Points

- PowerPC64 target writer behavior for TOC, stubs, TLS, local entry, branch reach, PLT/GOT, and ABI metadata depending on the fixture.
- Relocation names in the checks tie the assembly fixture to concrete ELF relocation enums and target relocation handlers.
- Negative checks integrate command-line diagnostics with lit so failures remain part of the public compatibility contract.

## Risks

- The fixture is intentionally narrow: it protects the observed global offset table layout, 64-bit PC-relative relocation handling, PC-relative GOT relaxation contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Relocation assertions are sensitive to instruction encoding, addend pairing, sign extension, relaxation, and symbol visibility; small backend changes can shift bytes or relocation tables.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.
- Diagnostic tests must distinguish the intended error from earlier parser, assembler, or missing-tool failures.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: ppc`.
- Passing requires all 18 RUN line(s) to complete with the expected exit status and all 185 checked output line(s) to match.
- Expected-failure commands must fail for the checked reason; an unexpected successful link or different diagnostic is a regression signal.
- Relocation-table, dynamic-relocation, or encoded-instruction observations are the main build signal for target relocation correctness.
