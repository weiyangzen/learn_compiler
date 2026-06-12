# Research: sources/llvm-project/lld/test/ELF/ppc32-long-thunk.s

## Purpose

`sources/llvm-project/lld/test/ELF/ppc32-long-thunk.s` is an LLVM lld ELF lit regression test for long branch thunk generation on PowerPC32 ELF. It assembles or links focused fixtures for target triples `powerpc` and verifies PIE output, relocatable output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `llvm-nm`.
- Lit constraints: `REQUIRES: ppc`.
- FileCheck prefixes: `SEC`, `CHECK`, `CHECK-NEXT`, `PD-NEXT`, `PI-NEXT`, `PD`, `PI`, `NM`, `NM-NEXT`.
- Assembly/linker data structures include sections the default ELF sections and directives `section`, `globl`.
- Named symbol fixtures include `_start`, `high`.
- Linker options exercised include `-pie`, `-r`, `-T`, `-N`.

## Control Flow

The file contains 13 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-readelf`, `llvm-objdump`, `llvm-nm`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `REQUIRES: ppc`
- `llvm-mc`
- `ld.lld`
- `llvm-readelf`
- `llvm-objdump`
- `FileCheck`
- `llvm-nm`
- `lld ELF driver`
- `target triples `powerpc``

## Integration Points

- PowerPC ELF target writer behavior for branch stubs, TLS models, GOT/PLT relocations, copy relocations, and ifunc handling depending on the fixture.

## Risks

- The fixture is intentionally narrow: it protects the observed long branch thunk generation contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: ppc`.
- Passing requires all 13 RUN line(s) to complete with the expected exit status and all 50 checked output line(s) to match.
