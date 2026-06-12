# Research: sources/llvm-project/lld/test/ELF/obj-preempt-dso.s

## Purpose

`sources/llvm-project/lld/test/ELF/obj-preempt-dso.s` is an LLVM lld ELF lit regression test for object versus DSO preemption on generic ELF. It assembles or links focused fixtures for target triples `x86_64` and verifies shared-object output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `FileCheck`, `split-file`, `llvm-nm`.
- Lit constraints: `REQUIRES: x86`.
- FileCheck prefixes: `CHECK`, `CHECK-NEXT`, `CHECK-NOT`.
- Assembly/linker data structures include sections `.data` and directives `globl`, `hidden`, `symver`, `data`, `quad`, `type`, `protected`.
- Named symbol fixtures include `_start`, `a3`, `a1`, `b1`.
- Linker options exercised include `-shared`, `-r`, `-N`.

## Control Flow

The file contains 8 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test splits embedded auxiliary inputs; assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-nm`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `REQUIRES: x86`
- `llvm-mc`
- `ld.lld`
- `FileCheck`
- `split-file`
- `llvm-nm`
- `lld ELF driver`
- `target triples `x86_64``

## Integration Points

- Generic lld ELF script parsing, layout, dynamic relocation, note, symbol, program-header, and diagnostic paths depending on the fixture.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.

## Risks

- The fixture is intentionally narrow: it protects the observed object versus DSO preemption contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: x86`.
- Passing requires all 8 RUN line(s) to complete with the expected exit status and all 10 checked output line(s) to match.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
