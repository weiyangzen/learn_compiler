# Research: sources/llvm-project/lld/test/ELF/arm-data-relocs.s

## Purpose

Validates ARM ELF linker behavior for ARM ELF linker conformance for the named relocation or ABI case.

- Source length: 30 lines.
- Primary topic tags: ARM ELF linker conformance for the named relocation or ABI case.
- Representative local labels/functions: `_start`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.R_ARM_ABS`, `.R_ARM_PREL`
- declared global/weak symbols include `_start`
- relocation names checked or emitted include `R_ARM_ABS`, `R_ARM_PREL`
## Control Flow

- Assembler/linker flow has 10 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `--be8`.
- Check prefixes separate scenarios: `CHECK`, `LE`, `BE`.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7a-none-linux-gnueabi`, `armv7aeb-none-linux-gnueabi`
- tool pipeline: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`
- external test inputs/macros: `%S/Inputs/abs256.s`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-objdump disassembly as the observable interface for generated code and thunk layouts.
- Couples to shared test input files or macros, so changes to those inputs can affect this report target.
## Risks

- Relocation spelling and classification must stay aligned with ARM ELF ABI expectations and LLVM printer output.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-data-relocs.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 17 CHECK expectation lines, giving detailed regression coverage.
- Relocation validation is visible through readobj/readelf output and named `R_ARM_*` checks.
