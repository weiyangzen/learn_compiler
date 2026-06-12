# Research: sources/llvm-project/lld/test/ELF/arm-thumb-alu.s

## Purpose

Validates ARM ELF linker behavior for Thumb instruction, relocation, or interworking behavior.

- Source length: 114 lines.
- Primary topic tags: Thumb instruction, relocation, or interworking behavior.
- Representative local labels/functions: `R_ARM_THM_ALU_ABS_G0_NC`, `R_ARM_THM_ALU_ABS_G1_NC`, `R_ARM_THM_ALU_ABS_G2_NC`, `R_ARM_THM_ALU_ABS_G3`, `sym1`, `sym2`, `fn`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly; uses embedded split-file inputs or linker scripts; mixes ARM and Thumb assembly directives.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.tests`, `.sym1`, `.sym2`, `.fn`
- relocation names checked or emitted include `R_ARM_THM_ALU_ABS_G0_NC`, `R_ARM_THM_ALU_ABS_G1_NC`, `R_ARM_THM_ALU_ABS_G2_NC`, `R_ARM_THM_ALU_ABS_G3`
## Control Flow

- Assembler/linker flow has 4 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `--script`.
- Embedded split-file blocks define separate assembly files, import libraries, or linker scripts used by the RUN lines.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `thumbv6m-unknown-linux-gnueabi`
- tool pipeline: `split-file`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-objdump disassembly as the observable interface for generated code and thunk layouts.
## Risks

- FileCheck sequencing is intentionally strict; address, padding, or thunk-layout changes can break the test even when behavior is broadly similar.
- Hard-coded addresses and section placements make this sensitive to layout algorithm changes.
- Relocation spelling and classification must stay aligned with ARM ELF ABI expectations and LLVM printer output.
- Thumb state bit handling and interworking thunk selection are easy regression points.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-thumb-alu.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 45 CHECK expectation lines, giving detailed regression coverage.
- Relocation validation is visible through readobj/readelf output and named `R_ARM_*` checks.
