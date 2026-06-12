# Research: sources/llvm-project/lld/test/ELF/mips-merge-abiflags.s

## Purpose

`sources/llvm-project/lld/test/ELF/mips-merge-abiflags.s` is an LLVM lld ELF lit regression test for MIPS ABI flags merging on MIPS ELF. It assembles or links focused fixtures for target triples `mips64-unknown-freebsd` and verifies linked ELF output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- Lit constraints: `REQUIRES: mips`.
- FileCheck prefixes: `CHECK`, `CHECK-NEXT`, `INPUT-OBJECT`, `INPUT-OBJECT-NEXT`.
- Assembly/linker data structures include sections `.MIPS.abiflags` and directives `globl`.
- Named symbol fixtures include `__start`.
- Linker options exercised include `-r`, `-N`.

## Control Flow

The file contains 5 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-readobj`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `REQUIRES: mips`
- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `FileCheck`
- `lld ELF driver`
- `target triples `mips64-unknown-freebsd``

## Integration Points

- MIPS target-specific relocation evaluation, GOT/GP/TLS handling, PLT generation, ABI metadata, and microMIPS mode transitions where present.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.

## Risks

- The fixture is intentionally narrow: it protects the observed MIPS ABI flags merging contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: mips`.
- Passing requires all 5 RUN line(s) to complete with the expected exit status and all 47 checked output line(s) to match.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
