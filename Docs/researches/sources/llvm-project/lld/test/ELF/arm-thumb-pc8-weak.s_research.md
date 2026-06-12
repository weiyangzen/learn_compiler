# Research: sources/llvm-project/lld/test/ELF/arm-thumb-pc8-weak.s

## Purpose

Validates ARM ELF linker behavior for Thumb instruction, relocation, or interworking behavior.

- Source length: 27 lines.
- Primary topic tags: Thumb instruction, relocation, or interworking behavior.
- Representative local labels/functions: `_start`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- declared global/weak symbols include `target`, `_start`
- typed symbols include `target:%function`
- relocation names checked or emitted include `R_ARM_THM_PC8`
## Control Flow

- Assembler/linker flow has 3 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `thumbv5-none-linux-gnueabi`
- tool pipeline: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-objdump disassembly as the observable interface for generated code and thunk layouts.
## Risks

- FileCheck sequencing is intentionally strict; address, padding, or thunk-layout changes can break the test even when behavior is broadly similar.
- Relocation spelling and classification must stay aligned with ARM ELF ABI expectations and LLVM printer output.
- Thumb state bit handling and interworking thunk selection are easy regression points.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-thumb-pc8-weak.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 7 CHECK expectation lines, giving detailed regression coverage.
- Relocation validation is visible through readobj/readelf output and named `R_ARM_*` checks.
