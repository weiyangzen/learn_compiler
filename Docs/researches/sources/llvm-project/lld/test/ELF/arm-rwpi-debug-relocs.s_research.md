# Research: sources/llvm-project/lld/test/ELF/arm-rwpi-debug-relocs.s

## Purpose

Validates ARM ELF linker behavior for ARM ELF linker conformance for the named relocation or ABI case.

- Source length: 54 lines.
- Primary topic tags: ARM ELF linker conformance for the named relocation or ABI case.
- Representative local labels/functions: `_start`, `rw`, `rw2`.
- Observed mechanisms: checks diagnostic text for warnings or errors; uses FileCheck prefixes to pin output shape; verifies generated code through disassembly; uses embedded split-file inputs or linker scripts.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `data1`, `data2`, `.debug_something`
- declared global/weak symbols include `_start`, `rw`, `rw2`
- typed symbols include `_start:%function`, `rw:%object`, `rw2:%object`
- relocation names checked or emitted include `R_ARM_SBREL32`
## Control Flow

- Assembler/linker flow has 4 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Check prefixes separate scenarios: `DISASM`.
- Embedded split-file blocks define separate assembly files, import libraries, or linker scripts used by the RUN lines.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7a`
- tool pipeline: `split-file`, `llvm-mc`, `ld.lld`, `FileCheck`, `llvm-objdump`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-objdump disassembly as the observable interface for generated code and thunk layouts.
## Risks

- Hard-coded addresses and section placements make this sensitive to layout algorithm changes.
- Relocation spelling and classification must stay aligned with ARM ELF ABI expectations and LLVM printer output.
- Diagnostic text is part of the contract and may need coordinated test updates if wording changes.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-rwpi-debug-relocs.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 13 CHECK expectation lines, giving detailed regression coverage.
- Relocation validation is visible through readobj/readelf output and named `R_ARM_*` checks.
