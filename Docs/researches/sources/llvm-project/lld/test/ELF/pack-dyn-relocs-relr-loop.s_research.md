# Research: sources/llvm-project/lld/test/ELF/pack-dyn-relocs-relr-loop.s

## Purpose

`sources/llvm-project/lld/test/ELF/pack-dyn-relocs-relr-loop.s` is an LLVM lld ELF lit regression test for Android/glibc packed dynamic relocation formats on generic ELF. It assembles or links focused fixtures for target triples `aarch64` and verifies PIE output, relocatable output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- Lit constraints: `REQUIRES: aarch64`.
- FileCheck prefixes: `CHECK`, `RELR`, `RELR-NEXT`.
- Relocation names under test: `R_AARCH64_RELATIVE`.
- Assembly/linker data structures include sections `.data`, `.rel.ro`, `.dynamic` and directives `section`, `align`, `space`, `quad`.
- Linker options exercised include `-pie`, `-r`, `--pack-dyn-relocs`, `-z`, `-N`.

## Control Flow

The file contains 3 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-readobj`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `REQUIRES: aarch64`
- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `FileCheck`
- `lld ELF driver`
- `target triples `aarch64``

## Integration Points

- Generic lld ELF script parsing, layout, dynamic relocation, note, symbol, program-header, and diagnostic paths depending on the fixture.
- Relocation names in the checks tie the assembly fixture to concrete ELF relocation enums and target relocation handlers.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.

## Risks

- The fixture is intentionally narrow: it protects the observed Android/glibc packed dynamic relocation formats contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Relocation assertions are sensitive to instruction encoding, addend pairing, sign extension, relaxation, and symbol visibility; small backend changes can shift bytes or relocation tables.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: aarch64`.
- Passing requires all 3 RUN line(s) to complete with the expected exit status and all 7 checked output line(s) to match.
- Relocation-table, dynamic-relocation, or encoded-instruction observations are the main build signal for target relocation correctness.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
