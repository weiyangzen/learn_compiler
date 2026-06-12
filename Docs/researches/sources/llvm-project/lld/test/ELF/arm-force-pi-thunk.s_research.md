# Research: sources/llvm-project/lld/test/ELF/arm-force-pi-thunk.s

## Purpose

Validates ARM ELF linker behavior for Thumb instruction, relocation, or interworking behavior.

- Source length: 89 lines.
- Primary topic tags: Thumb instruction, relocation, or interworking behavior.
- Representative local labels/functions: `low_target`, `low_target2`, `high_target`, `high_target2`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly; mixes ARM and Thumb assembly directives.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.text_low`, `.text_low2`, `.text_high`, `.text_high2`
- declared global/weak symbols include `_start`, `low_target`, `low_target2`, `high_target`, `high_target2`
- typed symbols include `low_target:%function`, `low_target2:%function`, `high_target:%function`, `high_target2:%function`
## Control Flow

- Assembler/linker flow has 8 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `--script`.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7a-none-linux-gnueabi`
- tool pipeline: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-objdump disassembly as the observable interface for generated code and thunk layouts.
## Risks

- FileCheck sequencing is intentionally strict; address, padding, or thunk-layout changes can break the test even when behavior is broadly similar.
- Hard-coded addresses and section placements make this sensitive to layout algorithm changes.
- Thumb state bit handling and interworking thunk selection are easy regression points.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-force-pi-thunk.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 48 CHECK expectation lines, giving detailed regression coverage.
