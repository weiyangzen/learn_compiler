# Research: sources/llvm-project/lld/test/ELF/mips-micro-jal.s

## Purpose

`sources/llvm-project/lld/test/ELF/mips-micro-jal.s` is an LLVM lld ELF lit regression test for microMIPS encodings and cross-mode calls on MIPS ELF. It assembles or links focused fixtures for target triples `mips-unknown-linux`, `mipsel-unknown-linux` and verifies shared-object output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.
- Lit constraints: `REQUIRES: mips`.
- FileCheck prefixes: `R2`, `R2-NEXT`, `R6`, `R6-NEXT`, `PLT`, `PLT-NEXT`.
- Assembly/linker data structures include sections `.text`, `.plt` and directives `text`, `set`, `global`.
- Named symbol fixtures include `micromips`, `__start`.
- Linker options exercised include `-shared`, `-r`, `--script`, `-N`.

## Control Flow

The file contains 48 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-readelf`, `llvm-objdump`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `REQUIRES: mips`
- `llvm-mc`
- `ld.lld`
- `llvm-readelf`
- `llvm-objdump`
- `FileCheck`
- `lld ELF driver`
- `target triples `mips-unknown-linux`, `mipsel-unknown-linux``

## Integration Points

- MIPS target-specific relocation evaluation, GOT/GP/TLS handling, PLT generation, ABI metadata, and microMIPS mode transitions where present.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.

## Risks

- The fixture is intentionally narrow: it protects the observed microMIPS encodings and cross-mode calls contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: mips`.
- Passing requires all 48 RUN line(s) to complete with the expected exit status and all 33 checked output line(s) to match.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
