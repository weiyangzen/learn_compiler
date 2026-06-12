# Research: sources/llvm-project/lld/test/ELF/ppc64-func-entry-points.s

## Purpose

`sources/llvm-project/lld/test/ELF/ppc64-func-entry-points.s` is an LLVM lld ELF lit regression test for 64-bit PC-relative relocation handling, entry point calculation, function entry point metadata on PowerPC64 ELF. It assembles or links focused fixtures for target triples `powerpc64le-unknown-linux`, `powerpc64-unknown-linux` and verifies linked ELF output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- FileCheck prefixes: default checks only.
- Assembly/linker data structures include sections `.text`, `.toc`, `.data` and directives `text`, `abiversion`, `globl`, `p2align`, `type`, `Lfunc_begin0`, `Lfunc_gep0`, `Lfunc_lep0`, `localentry`, `long`, `quad`, `Lfunc_end0`, `size`, `section`.
- Named symbol fixtures include `_start`, `glob`.
- Linker options exercised include `-r`, `-N`.

## Control Flow

The file contains 0 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-objdump`; matches stable textual observations through FileCheck prefixes.

## Dependencies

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

- The fixture is intentionally narrow: it protects the observed 64-bit PC-relative relocation handling, entry point calculation, function entry point metadata contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.

## Test and Build Signals

- Passing requires all 0 RUN line(s) to complete with the expected exit status and all 0 checked output line(s) to match.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
