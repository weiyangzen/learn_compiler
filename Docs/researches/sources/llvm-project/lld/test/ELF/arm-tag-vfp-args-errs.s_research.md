# Research: sources/llvm-project/lld/test/ELF/arm-tag-vfp-args-errs.s

## Purpose

Covers negative or reporting paths where invalid input should produce a stable diagnostic for ARM EABI VFP argument attribute merging.

- Source length: 85 lines.
- Primary topic tags: ARM EABI VFP argument attribute merging.
- Representative local labels/functions: `vendor_subsect_start`, `vendor_subsect_end`, `aeabi_subsect_start`, `file_subsubsect_start`, `file_subsubsect_end`, `aeabi_subsect_end`.
- Observed mechanisms: checks diagnostic text for warnings or errors; uses FileCheck prefixes to pin output shape; uses embedded split-file inputs or linker scripts; encodes ARM EABI build attributes directly in assembly.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.ARM.attributes`
- declared global/weak symbols include `_start`, `f1`
- typed symbols include `_start:%function`, `f1:%function`
## Control Flow

- Assembler/linker flow has 13 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Embedded split-file blocks define separate assembly files, import libraries, or linker scripts used by the RUN lines.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7a-none-linux-gnueabi`
- tool pipeline: `split-file`, `llvm-mc`, `ld.lld`, `FileCheck`, `not`
- external test inputs/macros: `%S/Inputs/arm-vfp-arg-base.s`, `%S/Inputs/arm-vfp-arg-vfp.s`, `%S/Inputs/arm-vfp-arg-toolchain.s`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Couples to shared test input files or macros, so changes to those inputs can affect this report target.
## Risks

- Diagnostic text is part of the contract and may need coordinated test updates if wording changes.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-tag-vfp-args-errs.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 15 CHECK expectation lines, giving detailed regression coverage.
- Negative RUN lines are expected to fail and are validated through captured stderr diagnostics.
