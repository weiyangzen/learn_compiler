# Research: sources/llvm-project/lld/test/ELF/ppc-reloc-copy.s

## Purpose

`sources/llvm-project/lld/test/ELF/ppc-reloc-copy.s` is an LLVM lld ELF lit regression test for copy relocation generation on PowerPC ELF. It assembles or links focused fixtures for target triples `powerpc`, `powerpc64` and verifies shared-object output, relocatable output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-nm`.
- Lit constraints: `REQUIRES: ppc`.
- FileCheck prefixes: `REL32`, `REL32-NEXT`, `NM32`, `REL64`, `REL64-NEXT`, `NM64`.
- Relocation names under test: `R_PPC_COPY`, `R_PPC64_COPY`.
- Assembly/linker data structures include sections `.rela.dyn` and directives minimal assembler directives.
- Linker options exercised include `-shared`, `-r`, `-N`.

## Control Flow

The file contains 12 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-readobj`, `llvm-nm`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `REQUIRES: ppc`
- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `FileCheck`
- `llvm-nm`
- `lld ELF driver`
- `target triples `powerpc`, `powerpc64``

## Integration Points

- PowerPC ELF target writer behavior for branch stubs, TLS models, GOT/PLT relocations, copy relocations, and ifunc handling depending on the fixture.
- Relocation names in the checks tie the assembly fixture to concrete ELF relocation enums and target relocation handlers.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.

## Risks

- The fixture is intentionally narrow: it protects the observed copy relocation generation contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Relocation assertions are sensitive to instruction encoding, addend pairing, sign extension, relaxation, and symbol visibility; small backend changes can shift bytes or relocation tables.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: ppc`.
- Passing requires all 12 RUN line(s) to complete with the expected exit status and all 9 checked output line(s) to match.
- Relocation-table, dynamic-relocation, or encoded-instruction observations are the main build signal for target relocation correctness.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
