# Research: sources/llvm-project/lld/test/ELF/pack-dyn-relocs-loop.s

## Purpose

`sources/llvm-project/lld/test/ELF/pack-dyn-relocs-loop.s` is an LLVM lld ELF lit regression test for Android/glibc packed dynamic relocation formats on generic ELF. It assembles or links focused fixtures for target triples `aarch64-linux-android` and verifies shared-object output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- FileCheck prefixes: default checks only.
- Assembly/linker data structures include sections `.rela.dyn`, `.data` and directives `data`, `long`, `section`, `quad`, `zero`, `p2align`.
- Linker options exercised include `-shared`, `-r`, `--pack-dyn-relocs`, `-z`, `-N`.

## Control Flow

The file contains 0 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-readobj`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `FileCheck`
- `lld ELF driver`
- `target triples `aarch64-linux-android``

## Integration Points

- Generic lld ELF script parsing, layout, dynamic relocation, note, symbol, program-header, and diagnostic paths depending on the fixture.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.

## Risks

- The fixture is intentionally narrow: it protects the observed Android/glibc packed dynamic relocation formats contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.

## Test and Build Signals

- Passing requires all 0 RUN line(s) to complete with the expected exit status and all 0 checked output line(s) to match.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
