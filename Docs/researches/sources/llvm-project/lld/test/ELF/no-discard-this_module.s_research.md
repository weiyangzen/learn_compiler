# Research: sources/llvm-project/lld/test/ELF/no-discard-this_module.s

## Purpose

`sources/llvm-project/lld/test/ELF/no-discard-this_module.s` is an LLVM lld ELF lit regression test for retention of special module sections on generic ELF. It assembles or links focused fixtures for target triples `x86_64-linux-gnu` and verifies linked ELF output with FileCheck assertions. It also records expected diagnostics for invalid or boundary-case inputs.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `not`.
- FileCheck prefixes: default checks only.
- Assembly/linker data structures include sections the default ELF sections and directives `global`, `section`, `byte`.
- Named symbol fixtures include `_start`.
- Linker options exercised include `-r`, `-N`.

## Control Flow

The file contains 0 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-readobj`; matches stable textual observations through FileCheck prefixes; uses `not` or checked stderr paths for expected failures.

## Dependencies

- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `FileCheck`
- `not`
- `lld ELF driver`
- `target triples `x86_64-linux-gnu``

## Integration Points

- Generic lld ELF script parsing, layout, dynamic relocation, note, symbol, program-header, and diagnostic paths depending on the fixture.
- Negative checks integrate command-line diagnostics with lit so failures remain part of the public compatibility contract.

## Risks

- The fixture is intentionally narrow: it protects the observed retention of special module sections contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.
- Diagnostic tests must distinguish the intended error from earlier parser, assembler, or missing-tool failures.

## Test and Build Signals

- Passing requires all 0 RUN line(s) to complete with the expected exit status and all 0 checked output line(s) to match.
- Expected-failure commands must fail for the checked reason; an unexpected successful link or different diagnostic is a regression signal.
