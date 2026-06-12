# Research: sources/llvm-project/lld/test/ELF/arm-tag-vfp-args.s

## Purpose

Validates ARM ELF linker behavior for ARM EABI VFP argument attribute merging.

- Source length: 72 lines.
- Primary topic tags: ARM EABI VFP argument attribute merging.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies ELF sections, symbols, headers, or relocations; encodes ARM EABI build attributes directly in assembly.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- declared global/weak symbols include `_start`
- typed symbols include `_start:%function`
## Control Flow

- Assembler/linker flow has 19 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7a-none-linux-gnueabi`
- tool pipeline: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`
- external test inputs/macros: `%S/Inputs/arm-vfp-arg-base.s`, `%S/Inputs/arm-vfp-arg-vfp.s`, `%S/Inputs/arm-vfp-arg-toolchain.s`, `%S/Inputs/arm-vfp-arg-compat.s`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-readelf/readobj as the observable interface for ELF metadata, relocations, and program headers.
- Couples to shared test input files or macros, so changes to those inputs can affect this report target.
## Risks

- Main risk is accidental drift between lld ARM backend output and the fixed FileCheck expectations.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-tag-vfp-args.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 34 CHECK expectation lines, giving detailed regression coverage.
