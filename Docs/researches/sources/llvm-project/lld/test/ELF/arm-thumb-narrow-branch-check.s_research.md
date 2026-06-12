# Research: sources/llvm-project/lld/test/ELF/arm-thumb-narrow-branch-check.s

## Purpose

Validates ARM ELF linker behavior for Thumb instruction, relocation, or interworking behavior.

- Source length: 94 lines.
- Primary topic tags: Thumb instruction, relocation, or interworking behavior.
- Representative local labels/functions: `callee_low`, `_start`, `callee_high`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly; mixes ARM and Thumb assembly directives.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.callee_low`, `.callee_high`
- declared global/weak symbols include `callee_low_far`, `callee_low_near`, `callee_low`, `_start`, `callee_high`, `callee_high_near`, `callee_high_far`
- typed symbols include `callee_low_far:%function`, `callee_low_near:%function`, `callee_low:%function`, `_start:%function`, `callee_high:%function`, `callee_high_near:%function`, `callee_high_far:%function`
- relocation names checked or emitted include `R_ARM_THM_JUMP11`, `R_ARM_THM_JUMP8`
## Control Flow

- Assembler/linker flow has 9 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `--script`.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `thumbv7a-none-linux-gnueabi`
- tool pipeline: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`
- external test inputs/macros: `%S/Inputs/arm-thumb-narrow-branch.o`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-objdump disassembly as the observable interface for generated code and thunk layouts.
- Couples to shared test input files or macros, so changes to those inputs can affect this report target.
## Risks

- FileCheck sequencing is intentionally strict; address, padding, or thunk-layout changes can break the test even when behavior is broadly similar.
- Hard-coded addresses and section placements make this sensitive to layout algorithm changes.
- Relocation spelling and classification must stay aligned with ARM ELF ABI expectations and LLVM printer output.
- Thumb state bit handling and interworking thunk selection are easy regression points.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-thumb-narrow-branch-check.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 39 CHECK expectation lines, giving detailed regression coverage.
- Relocation validation is visible through readobj/readelf output and named `R_ARM_*` checks.
