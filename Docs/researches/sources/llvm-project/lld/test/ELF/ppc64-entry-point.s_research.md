# Research: sources/llvm-project/lld/test/ELF/ppc64-entry-point.s

## Purpose

`sources/llvm-project/lld/test/ELF/ppc64-entry-point.s` is an LLVM lld ELF lit regression test for 64-bit PC-relative relocation handling, entry point calculation on PowerPC64 ELF. It assembles or links focused fixtures for target triples `powerpc64le-unknown-linux`, `powerpc64-unknown-linux` and verifies linked ELF output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `llvm-nm`.
- Lit constraints: `REQUIRES: ppc`.
- FileCheck prefixes: `NM-DAG`, `CHECK`, `CHECK-NEXT`.
- Relocation names under test: `R_PPC64_REL16_HA`, `R_PPC64_REL16_LO`.
- Assembly/linker data structures include sections `.text` and directives `text`, `abiversion`, `globl`, `p2align`, `type`, `Lfunc_begin0`, `Lfunc_gep0`, `Lfunc_end0`, `size`.
- Named symbol fixtures include `_start`.
- Linker options exercised include `-r`, `-N`.

## Control Flow

The file contains 8 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-objdump`, `llvm-nm`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `REQUIRES: ppc`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- `llvm-nm`
- `lld ELF driver`
- `target triples `powerpc64le-unknown-linux`, `powerpc64-unknown-linux``

## Integration Points

- PowerPC64 target writer behavior for TOC, stubs, TLS, local entry, branch reach, PLT/GOT, and ABI metadata depending on the fixture.
- Relocation names in the checks tie the assembly fixture to concrete ELF relocation enums and target relocation handlers.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.

## Risks

- The fixture is intentionally narrow: it protects the observed 64-bit PC-relative relocation handling, entry point calculation contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Relocation assertions are sensitive to instruction encoding, addend pairing, sign extension, relaxation, and symbol visibility; small backend changes can shift bytes or relocation tables.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: ppc`.
- Passing requires all 8 RUN line(s) to complete with the expected exit status and all 7 checked output line(s) to match.
- Relocation-table, dynamic-relocation, or encoded-instruction observations are the main build signal for target relocation correctness.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
