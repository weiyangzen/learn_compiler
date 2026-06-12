# Research: sources/llvm-project/lld/test/ELF/arm-tag-vfp-args-illegal.s

## Purpose

Covers negative or reporting paths where invalid input should produce a stable diagnostic for ARM EABI VFP argument attribute merging.

- Source length: 21 lines.
- Primary topic tags: ARM EABI VFP argument attribute merging.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; encodes ARM EABI build attributes directly in assembly.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- declared global/weak symbols include `_start`
- typed symbols include `_start:%function`
## Control Flow

- Assembler/linker flow has 2 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7a-none-linux-gnueabi`
- tool pipeline: `llvm-mc`, `ld.lld`, `FileCheck`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
## Risks

- Main risk is accidental drift between lld ARM backend output and the fixed FileCheck expectations.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-tag-vfp-args-illegal.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 4 CHECK expectation lines, giving detailed regression coverage.
