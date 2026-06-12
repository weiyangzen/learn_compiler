# Research: sources/llvm-project/lld/test/ELF/arm-copy.s

## Purpose

Validates ARM ELF linker behavior for ARM ELF linker conformance for the named relocation or ABI case.

- Source length: 77 lines.
- Primary topic tags: ARM ELF linker conformance for the named relocation or ABI case.
- Representative local labels/functions: `_start`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly; verifies ELF sections, symbols, headers, or relocations.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- declared global/weak symbols include `_start`
- relocation names checked or emitted include `R_ARM_COPY`
## Control Flow

- Assembler/linker flow has 7 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `-shared`, `-r`.
- Check prefixes separate scenarios: `CODE`, `RODATA`.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7a-none-linux-gnueabi`
- tool pipeline: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-objdump`
- external test inputs/macros: `%p/Inputs/relocation-copy-arm.s`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-objdump disassembly as the observable interface for generated code and thunk layouts.
- Uses llvm-readelf/readobj as the observable interface for ELF metadata, relocations, and program headers.
- Couples to shared test input files or macros, so changes to those inputs can affect this report target.
## Risks

- FileCheck sequencing is intentionally strict; address, padding, or thunk-layout changes can break the test even when behavior is broadly similar.
- Relocation spelling and classification must stay aligned with ARM ELF ABI expectations and LLVM printer output.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-copy.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 57 CHECK expectation lines, giving detailed regression coverage.
- Relocation validation is visible through readobj/readelf output and named `R_ARM_*` checks.
