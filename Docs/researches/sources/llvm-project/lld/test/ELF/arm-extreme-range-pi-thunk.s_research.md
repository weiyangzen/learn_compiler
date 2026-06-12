# Research: sources/llvm-project/lld/test/ELF/arm-extreme-range-pi-thunk.s

## Purpose

Validates ARM ELF linker behavior for ARM ELF linker conformance for the named relocation or ABI case.

- Source length: 85 lines.
- Primary topic tags: ARM ELF linker conformance for the named relocation or ABI case.
- Representative local labels/functions: `_start`, `high`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.text_high`
- declared global/weak symbols include `_start`, `high`
- typed symbols include `_start:%function`, `high:%function`
## Control Flow

- Assembler/linker flow has 10 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `--script`.
- Check prefixes separate scenarios: `CHECK-THUMB`.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7a-none-linux-gnueabi`, `thumbv7a-none-linux-gnueabi`
- tool pipeline: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-objdump disassembly as the observable interface for generated code and thunk layouts.
## Risks

- FileCheck sequencing is intentionally strict; address, padding, or thunk-layout changes can break the test even when behavior is broadly similar.
- Hard-coded addresses and section placements make this sensitive to layout algorithm changes.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-extreme-range-pi-thunk.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 51 CHECK expectation lines, giving detailed regression coverage.
