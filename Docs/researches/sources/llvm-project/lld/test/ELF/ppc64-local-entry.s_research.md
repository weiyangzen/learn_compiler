# Research: sources/llvm-project/lld/test/ELF/ppc64-local-entry.s

## Purpose

`sources/llvm-project/lld/test/ELF/ppc64-local-entry.s` is an LLVM lld ELF lit regression test for 64-bit PC-relative relocation handling, PowerPC64 local entry point st_other handling on PowerPC64 ELF. It assembles or links focused fixtures for target triples `powerpc64` and verifies relocatable output with FileCheck assertions. It also records expected diagnostics for invalid or boundary-case inputs.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`.
- Lit constraints: `REQUIRES: ppc`.
- FileCheck prefixes: default checks only.
- Assembly/linker data structures include sections `.symtab`, `.text` and directives `text`, `abiversion`, `globl`, `p2align`, `type`, `Lfunc_begin0`, `Lfunc_gep0`, `Lfunc_lep0`, `localentry`, `long`, `quad`, `Lfunc_end0`, `size`, `lcomm`.
- Named symbol fixtures include `_start`, `g`.
- Linker options exercised include `-r`.

## Control Flow

The file contains 3 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-objdump`; matches stable textual observations through FileCheck prefixes; uses `not` or checked stderr paths for expected failures.

## Dependencies

- `REQUIRES: ppc`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- `not`
- `lld ELF driver`
- `target triples `powerpc64``

## Integration Points

- PowerPC64 target writer behavior for TOC, stubs, TLS, local entry, branch reach, PLT/GOT, and ABI metadata depending on the fixture.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.
- Negative checks integrate command-line diagnostics with lit so failures remain part of the public compatibility contract.

## Risks

- The fixture is intentionally narrow: it protects the observed 64-bit PC-relative relocation handling, PowerPC64 local entry point st_other handling contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.
- Diagnostic tests must distinguish the intended error from earlier parser, assembler, or missing-tool failures.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: ppc`.
- Passing requires all 3 RUN line(s) to complete with the expected exit status and all 1 checked output line(s) to match.
- Expected-failure commands must fail for the checked reason; an unexpected successful link or different diagnostic is a regression signal.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
