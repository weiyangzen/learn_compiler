# Research: sources/llvm-project/lld/test/ELF/arm-mov-relocs.s

## Purpose

Validates ARM ELF linker behavior for ARM ELF linker conformance for the named relocation or ABI case.

- Source length: 278 lines.
- Primary topic tags: ARM ELF linker conformance for the named relocation or ABI case.
- Representative local labels/functions: `_start`, `label`, `label1`, `label2`, `label3`, `label3.4`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.R_ARM_MOVW_ABS_NC`, `.R_ARM_MOVT_ABS`, `.R_ARM_MOVW_PREL_NC`, `.R_ARM_MOVT_PREL`, `.R_ARM_MOVW_BREL_NC`, `.R_ARM_MOVT_BREL`, `.R_ARM_THM_MOVW_ABS_NC`, `.R_ARM_THM_MOVT_ABS`, `.R_ARM_THM_MOVW_PREL_NC`, `.R_ARM_THM_MOVT_PREL`, ...
- declared global/weak symbols include `_start`
- relocation names checked or emitted include `R_ARM_MOVW_ABS_NC`, `R_ARM_MOVT_ABS`, `R_ARM_MOVW_PREL_NC`, `R_ARM_MOVT_PREL`, `R_ARM_MOVW_BREL_NC`, `R_ARM_MOVT_BREL`, `R_ARM_THM_MOVW_ABS_NC`, `R_ARM_THM_MOVT_ABS`, `R_ARM_THM_MOVW_PREL_NC`, `R_ARM_THM_MOVT_PREL`, ...
## Control Flow

- Assembler/linker flow has 16 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `--be8`.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7a-unknown-linux-gnueabi`, `thumbv7a-unknown-linux-gnueabi`, `armv7aeb-unknown-linux-gnueabi`, `thumbv7aeb-unknown-linux-gnueabi`
- tool pipeline: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-objdump disassembly as the observable interface for generated code and thunk layouts.
## Risks

- Hard-coded addresses and section placements make this sensitive to layout algorithm changes.
- Relocation spelling and classification must stay aligned with ARM ELF ABI expectations and LLVM printer output.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-mov-relocs.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 101 CHECK expectation lines, giving detailed regression coverage.
- Relocation validation is visible through readobj/readelf output and named `R_ARM_*` checks.
