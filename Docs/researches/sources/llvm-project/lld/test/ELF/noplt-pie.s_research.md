# Research: sources/llvm-project/lld/test/ELF/noplt-pie.s

## Purpose

`sources/llvm-project/lld/test/ELF/noplt-pie.s` is an LLVM lld ELF lit regression test for procedure linkage table layout, PIE non-PLT call relocations, position-independent executable linking on generic ELF. It assembles or links focused fixtures for target triples `x86_64-unknown-linux` and verifies shared-object output, relocatable output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- Lit constraints: `REQUIRES: x86`.
- FileCheck prefixes: `CHECK`, `CHECK-NOT`, `CHECK-NEXT`.
- Relocation names under test: `R_X86_64_GLOB_DAT`.
- Assembly/linker data structures include sections `.plt`, `.rela.dyn` and directives `global`.
- Named symbol fixtures include `_start`.
- Linker options exercised include `-shared`, `-r`, `-N`, `--hash-style`.

## Control Flow

The file contains 5 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-readobj`; matches stable textual observations through FileCheck prefixes.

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
- Relocation names in the checks tie the assembly fixture to concrete ELF relocation enums and target relocation handlers.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.

## Risks

- The fixture is intentionally narrow: it protects the observed procedure linkage table layout, PIE non-PLT call relocations, position-independent executable linking contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Relocation assertions are sensitive to instruction encoding, addend pairing, sign extension, relaxation, and symbol visibility; small backend changes can shift bytes or relocation tables.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: x86`.
- Passing requires all 5 RUN line(s) to complete with the expected exit status and all 9 checked output line(s) to match.
- Relocation-table, dynamic-relocation, or encoded-instruction observations are the main build signal for target relocation correctness.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
