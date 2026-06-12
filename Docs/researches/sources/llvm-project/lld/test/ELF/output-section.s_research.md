# Research: sources/llvm-project/lld/test/ELF/output-section.s

## Purpose

`sources/llvm-project/lld/test/ELF/output-section.s` is an LLVM lld ELF lit regression test for linker-script output section placement on generic ELF. It assembles or links focused fixtures for target triples `x86_64-unknown-linux` and verifies linked ELF output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- FileCheck prefixes: default checks only.
- Assembly/linker data structures include sections the default ELF sections and directives `section`, `global`.
- Named symbol fixtures include `foo_sym`, `bar_sym`, `_start`.
- Linker options exercised include `-r`, `-N`.

## Control Flow

The file contains 0 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-readobj`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `FileCheck`
- `lld ELF driver`
- `target triples `x86_64-unknown-linux``

## Integration Points

- Generic lld ELF script parsing, layout, dynamic relocation, note, symbol, program-header, and diagnostic paths depending on the fixture.

## Risks

- The fixture is intentionally narrow: it protects the observed linker-script output section placement contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.

## Test and Build Signals

- Passing requires all 0 RUN line(s) to complete with the expected exit status and all 0 checked output line(s) to match.
