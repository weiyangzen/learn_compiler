# Research: sources/llvm-project/lld/test/ELF/ppc64-dtprel.s

## Purpose

`sources/llvm-project/lld/test/ELF/ppc64-dtprel.s` is an LLVM lld ELF lit regression test for 64-bit PC-relative relocation handling, TLS DTP-relative relocation handling on PowerPC64 ELF. It assembles or links focused fixtures for target triples `powerpc64le-unknown-linux`, `powerpc64-unknown-linux` and verifies shared-object output, relocatable output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.
- FileCheck prefixes: default checks only.
- Relocation names under test: `R_PPC64_DTPREL16`, `R_PPC64_DTPREL16_DS`, `R_PPC64_DTPREL16_HIGHESTA`, `R_PPC64_DTPREL16_HIGHERA`, `R_PPC64_DTPREL16_HA`, `R_PPC64_DTPREL16_LO`, `R_PPC64_DTPREL16_HIGHEST`, `R_PPC64_DTPREL16_HIGHER`, `R_PPC64_DTPREL16_HI`, `R_PPC64_DTPREL64`, `R_PPC64_DTPMOD64`.
- Assembly/linker data structures include sections `.got`, `.text`, `.debug_addr`, `.tdata`, `.rela.text`, `.rela.debug_addr`, `.rela.dyn` and directives `text`, `abiversion`, `globl`, `p2align`, `type`, `Lfunc_gep0`, `Lfunc_lep0`, `localentry`, `Lfunc_gep1`, `Lfunc_lep1`, `Lfunc_gep2`, `Lfunc_lep2`, `section`, `quad`.
- Named symbol fixtures include `test`, `test_64`, `test_adjusted`, `test_not_adjusted`, `i`, `k`.
- Linker options exercised include `-shared`, `-r`, `-N`.

## Control Flow

The file contains 0 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-readelf`, `llvm-objdump`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `llvm-mc`
- `ld.lld`
- `llvm-readelf`
- `llvm-objdump`
- `FileCheck`
- `lld ELF driver`
- `target triples `powerpc64le-unknown-linux`, `powerpc64-unknown-linux``

## Integration Points

- PowerPC64 target writer behavior for TOC, stubs, TLS, local entry, branch reach, PLT/GOT, and ABI metadata depending on the fixture.
- Relocation names in the checks tie the assembly fixture to concrete ELF relocation enums and target relocation handlers.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.

## Risks

- The fixture is intentionally narrow: it protects the observed 64-bit PC-relative relocation handling, TLS DTP-relative relocation handling contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Relocation assertions are sensitive to instruction encoding, addend pairing, sign extension, relaxation, and symbol visibility; small backend changes can shift bytes or relocation tables.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.

## Test and Build Signals

- Passing requires all 0 RUN line(s) to complete with the expected exit status and all 0 checked output line(s) to match.
- Relocation-table, dynamic-relocation, or encoded-instruction observations are the main build signal for target relocation correctness.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
