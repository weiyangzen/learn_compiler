# Research: sources/llvm-project/lld/test/ELF/no-obj.s

## Purpose

`sources/llvm-project/lld/test/ELF/no-obj.s` is an LLVM lld ELF lit regression test for missing object diagnostics on generic ELF. It assembles or links focused fixtures for target triples `x86_64-pc-linux` and verifies linked ELF output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-ar`.
- FileCheck prefixes: default checks only.
- Assembly/linker data structures include sections the default ELF sections and directives `global`.
- Named symbol fixtures include `_start`.

## Control Flow

The file contains 0 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; archives object fixtures; links them with `ld.lld` under the options being tested.

## Dependencies

- `llvm-mc`
- `ld.lld`
- `llvm-ar`
- `lld ELF driver`
- `target triples `x86_64-pc-linux``

## Integration Points

- Generic lld ELF script parsing, layout, dynamic relocation, note, symbol, program-header, and diagnostic paths depending on the fixture.

## Risks

- The fixture is intentionally narrow: it protects the observed missing object diagnostics contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.

## Test and Build Signals

- Passing requires all 0 RUN line(s) to complete with the expected exit status and all 0 checked output line(s) to match.
