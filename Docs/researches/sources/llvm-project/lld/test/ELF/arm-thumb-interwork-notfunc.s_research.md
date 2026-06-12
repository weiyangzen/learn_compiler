# Research: sources/llvm-project/lld/test/ELF/arm-thumb-interwork-notfunc.s

## Purpose

Validates ARM/Thumb state transitions and linker-generated interworking thunks for the architecture mode covered by the test.

- Source length: 142 lines.
- Primary topic tags: Thumb instruction, relocation, or interworking behavior.
- Representative local labels/functions: `arm_func_with_notype`, `arm_func_with_explicit_notype`, `thumb_func_with_notype`, `thumb_func_with_explicit_notype`, `_start`, `thumb_caller`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly; mixes ARM and Thumb assembly directives.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.arm_target`, `.thumb_target`, `.arm_caller`, `.thumb_caller`
- declared global/weak symbols include `_start`, `thumb_caller`
- typed symbols include `arm_func_with_explicit_notype:%notype`, `thumb_func_with_explicit_notype:%notype`, `arm_func_with_notype:%function`, `arm_func_with_explicit_notype:%function`, `thumb_func_with_notype:%function`, `thumb_func_with_explicit_notype:%function`
- relocation names checked or emitted include `R_ARM_CALL`, `R_ARM_THM_CALL`
## Control Flow

- Assembler/linker flow has 3 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Check prefixes separate scenarios: `WARN`.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7a-linux-gnueabihf`
- tool pipeline: `llvm-mc`, `ld.lld`, `FileCheck`, `llvm-objdump`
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

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-thumb-interwork-notfunc.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 59 CHECK expectation lines, giving detailed regression coverage.
- Relocation validation is visible through readobj/readelf output and named `R_ARM_*` checks.
