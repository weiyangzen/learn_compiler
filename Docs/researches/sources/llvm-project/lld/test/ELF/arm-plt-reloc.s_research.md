# Research: sources/llvm-project/lld/test/ELF/arm-plt-reloc.s

## Purpose

Validates ARM ELF linker behavior for PLT/GOT generation and relocation behavior, GOT addressing and dynamic data relocation behavior.

- Source length: 426 lines.
- Primary topic tags: PLT/GOT generation and relocation behavior; GOT addressing and dynamic data relocation behavior.
- Representative local labels/functions: `_start`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly; verifies ELF sections, symbols, headers, or relocations.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- declared global/weak symbols include `_start`
- typed symbols include `_start:%function`
- relocation names checked or emitted include `R_ARM_JUMP_SLOT`
- dynamic linking structures: `.plt`, `.got.plt`, `.rel.plt`, and PLT/GOT slot relocations
## Control Flow

- Assembler/linker flow has 61 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `-shared`, `-r`, `--be8`, `--script`.
- Check prefixes separate scenarios: `DSO`, `CHECKHIGH`, `DSORELHIGH`, `CHECKLONG`, `DSORELLONG`, `CHECKLONG-EB`, `CHECKMIX`, `DSORELMIX`, `CHECKMIX-EB`.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7a-none-linux-gnueabi`, `armv7aeb-none-linux-gnueabi`
- tool pipeline: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `llvm-readobj`
- external test inputs/macros: `%p/Inputs/arm-plt-reloc.s`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-objdump disassembly as the observable interface for generated code and thunk layouts.
- Uses llvm-readelf/readobj as the observable interface for ELF metadata, relocations, and program headers.
- Couples to shared test input files or macros, so changes to those inputs can affect this report target.
## Risks

- FileCheck sequencing is intentionally strict; address, padding, or thunk-layout changes can break the test even when behavior is broadly similar.
- Hard-coded addresses and section placements make this sensitive to layout algorithm changes.
- Relocation spelling and classification must stay aligned with ARM ELF ABI expectations and LLVM printer output.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-plt-reloc.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 379 CHECK expectation lines, giving detailed regression coverage.
- Relocation validation is visible through readobj/readelf output and named `R_ARM_*` checks.
