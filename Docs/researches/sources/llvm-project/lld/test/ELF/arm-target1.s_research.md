# Research: sources/llvm-project/lld/test/ELF/arm-target1.s

## Purpose

Validates ARM ELF linker behavior for ARM TARGET1/TARGET2 relocation policy.

- Source length: 37 lines.
- Primary topic tags: ARM TARGET1/TARGET2 relocation policy.
- Representative local labels/functions: `patatino`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly; verifies ELF sections, symbols, headers, or relocations.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- relocation names checked or emitted include `R_ARM_TARGET1`
## Control Flow

- Assembler/linker flow has 12 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `-r`, `-shared`, `--target1-rel`.
- Check prefixes separate scenarios: `RELOC`, `RELATIVE`, `ABS`.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7a-none-linux-gnueabi`
- tool pipeline: `llvm-mc`, `llvm-readobj`, `FileCheck`, `ld.lld`, `llvm-objdump`, `not`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-objdump disassembly as the observable interface for generated code and thunk layouts.
- Uses llvm-readelf/readobj as the observable interface for ELF metadata, relocations, and program headers.
## Risks

- Relocation spelling and classification must stay aligned with ARM ELF ABI expectations and LLVM printer output.
- Diagnostic text is part of the contract and may need coordinated test updates if wording changes.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-target1.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 27 CHECK expectation lines, giving detailed regression coverage.
- Relocation validation is visible through readobj/readelf output and named `R_ARM_*` checks.
- Negative RUN lines are expected to fail and are validated through captured stderr diagnostics.
