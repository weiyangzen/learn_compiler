# Research: sources/llvm-project/lld/test/ELF/pie.s

## Purpose

`sources/llvm-project/lld/test/ELF/pie.s` is an LLVM lld ELF lit regression test for position-independent executable linking on generic ELF. It assembles or links focused fixtures for target triples `x86_64-unknown-linux` and verifies PIE output, relocatable output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- Lit constraints: `REQUIRES: x86`.
- FileCheck prefixes: `CHECK`, `CHECK-NEXT`, `NOPIE-NOT`.
- Assembly/linker data structures include sections the default ELF sections and directives `globl`.
- Named symbol fixtures include `_start`.
- Linker options exercised include `-pie`, `-r`, `-N`.

## Control Flow

The file contains 10 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-readobj`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `REQUIRES: x86`
- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `FileCheck`
- `lld ELF driver`
- `target triples `x86_64-unknown-linux``

## Integration Points

- Generic lld ELF script parsing, layout, dynamic relocation, note, symbol, program-header, and diagnostic paths depending on the fixture.

## Risks

- The fixture is intentionally narrow: it protects the observed position-independent executable linking contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: x86`.
- Passing requires all 10 RUN line(s) to complete with the expected exit status and all 34 checked output line(s) to match.
