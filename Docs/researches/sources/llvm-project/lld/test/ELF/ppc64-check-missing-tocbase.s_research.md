# Research: sources/llvm-project/lld/test/ELF/ppc64-check-missing-tocbase.s

## Purpose

`sources/llvm-project/lld/test/ELF/ppc64-check-missing-tocbase.s` is an LLVM lld ELF lit regression test for 64-bit PC-relative relocation handling, missing TOC base diagnostics on PowerPC64 ELF. It assembles or links focused fixtures for target triples `powerpc64le` and verifies shared-object output, relocatable output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.
- Lit constraints: `REQUIRES: ppc`.
- FileCheck prefixes: `INPUT-REL`, `INPUT-REL-NEXT`, `INPUT-ASM-LABEL`, `INPUT-ASM`, `INPUT-ASM-NEXT`, `SO-REL`, `SO-GOT`, `SO-SYM`.
- Relocation names under test: `R_PPC64_GOT_PCREL34`, `R_PPC64_PCREL_OPT`, `R_PPC64_GLOB_DAT`.
- Assembly/linker data structures include sections `.got`, `.rela.text`, `.rela.dyn`, `.symtab` and directives `Lpcrel0`, `reloc`, `globl`, `p2align`, `long`, `size`.
- Named symbol fixtures include `glob_int`.
- Linker options exercised include `-shared`, `-r`, `-N`.

## Control Flow

The file contains 7 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-readobj`, `llvm-readelf`, `llvm-objdump`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `REQUIRES: ppc`
- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `llvm-readelf`
- `llvm-objdump`
- `FileCheck`
- `lld ELF driver`
- `target triples `powerpc64le``

## Integration Points

- PowerPC64 target writer behavior for TOC, stubs, TLS, local entry, branch reach, PLT/GOT, and ABI metadata depending on the fixture.
- Relocation names in the checks tie the assembly fixture to concrete ELF relocation enums and target relocation handlers.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.

## Risks

- The fixture is intentionally narrow: it protects the observed 64-bit PC-relative relocation handling, missing TOC base diagnostics contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Relocation assertions are sensitive to instruction encoding, addend pairing, sign extension, relaxation, and symbol visibility; small backend changes can shift bytes or relocation tables.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: ppc`.
- Passing requires all 7 RUN line(s) to complete with the expected exit status and all 15 checked output line(s) to match.
- Relocation-table, dynamic-relocation, or encoded-instruction observations are the main build signal for target relocation correctness.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
