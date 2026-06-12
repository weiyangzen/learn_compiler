# Research: sources/llvm-project/lld/test/ELF/package-metadata.s

## Purpose

`sources/llvm-project/lld/test/ELF/package-metadata.s` is an LLVM lld ELF lit regression test for package metadata note emission on generic ELF. It assembles or links focused fixtures for target triples `x86_64` and verifies linked ELF output with FileCheck assertions. It also records expected diagnostics for invalid or boundary-case inputs.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`, `split-file`.
- Lit constraints: `REQUIRES: x86`.
- FileCheck prefixes: `NOTE`, `NOTE-NEXT`, `FIRST-NEXT`, `SECOND-NEXT`, `ERR`.
- Assembly/linker data structures include sections `.note.package` and directives `globl`.
- Named symbol fixtures include `_start`.
- Linker options exercised include `-r`, `-N`.

## Control Flow

The file contains 11 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test splits embedded auxiliary inputs; assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-readelf`; matches stable textual observations through FileCheck prefixes; uses `not` or checked stderr paths for expected failures.

## Dependencies

- `REQUIRES: x86`
- `llvm-mc`
- `ld.lld`
- `llvm-readelf`
- `FileCheck`
- `not`
- `split-file`
- `lld ELF driver`
- `target triples `x86_64``

## Integration Points

- Generic lld ELF script parsing, layout, dynamic relocation, note, symbol, program-header, and diagnostic paths depending on the fixture.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.
- Negative checks integrate command-line diagnostics with lit so failures remain part of the public compatibility contract.

## Risks

- The fixture is intentionally narrow: it protects the observed package metadata note emission contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.
- Diagnostic tests must distinguish the intended error from earlier parser, assembler, or missing-tool failures.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: x86`.
- Passing requires all 11 RUN line(s) to complete with the expected exit status and all 7 checked output line(s) to match.
- Expected-failure commands must fail for the checked reason; an unexpected successful link or different diagnostic is a regression signal.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
