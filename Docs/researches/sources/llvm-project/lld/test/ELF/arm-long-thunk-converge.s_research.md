# Research: sources/llvm-project/lld/test/ELF/arm-long-thunk-converge.s

## Purpose

Validates ARM ELF linker behavior for ARM ELF linker conformance for the named relocation or ABI case.

- Source length: 29 lines.
- Primary topic tags: ARM ELF linker conformance for the named relocation or ABI case.
- Representative local labels/functions: `foo`, `bar`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.foo`, `.bar`
## Control Flow

- Assembler/linker flow has 5 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Check prefixes separate scenarios: `CHECK1`, `CHECK2`.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7-unknown-gnu`, `armv7a-linux-gnueabihf`
- tool pipeline: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`
- external test inputs/macros: `%S/Inputs/arm-long-thunk-converge.lds`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-objdump disassembly as the observable interface for generated code and thunk layouts.
- Couples to shared test input files or macros, so changes to those inputs can affect this report target.
## Risks

- Main risk is accidental drift between lld ARM backend output and the fixed FileCheck expectations.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-long-thunk-converge.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 18 CHECK expectation lines, giving detailed regression coverage.
