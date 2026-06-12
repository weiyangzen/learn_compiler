# Research: sources/llvm-project/lld/test/ELF/non-alloc-link-order-gc.s

## Purpose

`sources/llvm-project/lld/test/ELF/non-alloc-link-order-gc.s` is an LLVM lld ELF lit regression test for link-order section garbage collection on generic ELF. It assembles or links focused fixtures for target triples `x86_64-unknown-linux` and verifies linked ELF output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Lit constraints: `REQUIRES: x86`.
- FileCheck prefixes: `CHECK`, `CHECK-EMPTY`, `CHECK-NEXT`.
- Assembly/linker data structures include sections `.text` and directives `section`, `globl`, `byte`.
- Named symbol fixtures include `live`, `dead`, `_start`.
- Linker options exercised include `--gc-sections`, `-N`.

## Control Flow

The file contains 3 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-objdump`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `REQUIRES: x86`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- `lld ELF driver`
- `target triples `x86_64-unknown-linux``

## Integration Points

- Generic lld ELF script parsing, layout, dynamic relocation, note, symbol, program-header, and diagnostic paths depending on the fixture.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.

## Risks

- The fixture is intentionally narrow: it protects the observed link-order section garbage collection contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: x86`.
- Passing requires all 3 RUN line(s) to complete with the expected exit status and all 7 checked output line(s) to match.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
