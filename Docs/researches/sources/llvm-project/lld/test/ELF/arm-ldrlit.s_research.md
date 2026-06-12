# Research: sources/llvm-project/lld/test/ELF/arm-ldrlit.s

## Purpose

Validates ARM ELF linker behavior for Thumb instruction, relocation, or interworking behavior, literal-load relocation range and diagnostic behavior.

- Source length: 169 lines.
- Primary topic tags: Thumb instruction, relocation, or interworking behavior; literal-load relocation range and diagnostic behavior.
- Representative local labels/functions: `dat1`, `dat2`, `dat3`, `dat4`, `target1`, `target2`, `_start`, `pos`, `target3`, `target4`, `dat5`, `dat6`, ... .
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly; verifies ELF sections, symbols, headers, or relocations; mixes ARM and Thumb assembly directives.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.rodata.low`, `.text.low`, `.text.neg`, `.text.pos`, `.text.high`, `.data.high`
- declared global/weak symbols include `target1`, `_start`, `pos`, `target3`
- typed symbols include `target1:%function`, `target2:%function`, `_start:%function`, `pos:%function`, `target3:%function`
- relocation names checked or emitted include `R_ARM_LDR_PC_G0`
## Control Flow

- Assembler/linker flow has 12 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `--script`.
- Check prefixes separate scenarios: `SYMS`.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7a-none-eabi`
- tool pipeline: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-objdump`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-objdump disassembly as the observable interface for generated code and thunk layouts.
- Uses llvm-readelf/readobj as the observable interface for ELF metadata, relocations, and program headers.
## Risks

- FileCheck sequencing is intentionally strict; address, padding, or thunk-layout changes can break the test even when behavior is broadly similar.
- Hard-coded addresses and section placements make this sensitive to layout algorithm changes.
- Relocation spelling and classification must stay aligned with ARM ELF ABI expectations and LLVM printer output.
- Thumb state bit handling and interworking thunk selection are easy regression points.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-ldrlit.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 52 CHECK expectation lines, giving detailed regression coverage.
- Relocation validation is visible through readobj/readelf output and named `R_ARM_*` checks.
