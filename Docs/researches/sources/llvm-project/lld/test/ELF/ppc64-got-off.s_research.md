# Research: sources/llvm-project/lld/test/ELF/ppc64-got-off.s

## Purpose

`sources/llvm-project/lld/test/ELF/ppc64-got-off.s` is an LLVM lld ELF lit regression test for global offset table layout, 64-bit PC-relative relocation handling, PowerPC64 GOT offset calculation on PowerPC64 ELF. It assembles or links focused fixtures for target triples `powerpc64le-unknown-linux`, `powerpc64-unknown-linux` and verifies shared-object output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Lit constraints: `REQUIRES: ppc`.
- FileCheck prefixes: `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`, `OPT-LABEL`, `OPT`, `OPT-NEXT`.
- Assembly/linker data structures include sections `.text`, `.got`, `.data` and directives `abiversion`, `section`, `p2align`, `global`, `type`, `Lfunc_gep`, `Lfunc_lep`, `localentry`, `size`, `long`.
- Named symbol fixtures include `func`, `a`.
- Linker options exercised include `-shared`, `-N`.

## Control Flow

The file contains 12 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-objdump`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `REQUIRES: ppc`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- `lld ELF driver`
- `target triples `powerpc64le-unknown-linux`, `powerpc64-unknown-linux``

## Integration Points

- PowerPC64 target writer behavior for TOC, stubs, TLS, local entry, branch reach, PLT/GOT, and ABI metadata depending on the fixture.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.

## Risks

- The fixture is intentionally narrow: it protects the observed global offset table layout, 64-bit PC-relative relocation handling, PowerPC64 GOT offset calculation contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: ppc`.
- Passing requires all 12 RUN line(s) to complete with the expected exit status and all 17 checked output line(s) to match.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
