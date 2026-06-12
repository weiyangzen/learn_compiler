# Research: sources/llvm-project/lld/test/ELF/openbsd-phdr.s

## Purpose

`sources/llvm-project/lld/test/ELF/openbsd-phdr.s` is an LLVM lld ELF lit regression test for OpenBSD program header layout on generic ELF. It assembles or links focused fixtures for target triples `x86_64-unknown-openbsd` and verifies linked ELF output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `split-file`.
- Lit constraints: `REQUIRES: x86`.
- FileCheck prefixes: `RANDOMDATA`, `NOBTCFI`, `WXNEEDED`, `CHECK-NEXT`.
- Assembly/linker data structures include sections `.text` and directives `section`, `quad`, `text`, `openbsd.randomdata`.
- Linker options exercised include `-r`, `-z`, `-T`, `-N`.

## Control Flow

The file contains 11 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test splits embedded auxiliary inputs; assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-readelf`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `REQUIRES: x86`
- `llvm-mc`
- `ld.lld`
- `llvm-readelf`
- `FileCheck`
- `split-file`
- `lld ELF driver`
- `target triples `x86_64-unknown-openbsd``

## Integration Points

- Generic lld ELF script parsing, layout, dynamic relocation, note, symbol, program-header, and diagnostic paths depending on the fixture.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.

## Risks

- The fixture is intentionally narrow: it protects the observed OpenBSD program header layout contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: x86`.
- Passing requires all 11 RUN line(s) to complete with the expected exit status and all 13 checked output line(s) to match.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
