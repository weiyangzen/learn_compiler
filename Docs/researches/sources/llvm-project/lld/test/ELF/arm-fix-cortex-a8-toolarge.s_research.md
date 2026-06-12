# Research: sources/llvm-project/lld/test/ELF/arm-fix-cortex-a8-toolarge.s

## Purpose

Checks recognition and patching decisions for the ARM Cortex-A8 branch erratum sequence.

- Source length: 45 lines.
- Primary topic tags: Thumb instruction, relocation, or interworking behavior; Cortex-A8 branch erratum recognition and patch thunk behavior.
- Representative local labels/functions: `_start`, `target`, `target2`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; mixes ARM and Thumb assembly directives.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.text.01`, `.text.02`
- declared global/weak symbols include `_start`, `target`, `target2`
- typed symbols include `_start:%function`, `target:%function`
## Control Flow

- Assembler/linker flow has 2 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `--fix-cortex-a8`.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7a-linux-gnueabihf`
- tool pipeline: `llvm-mc`, `ld.lld`, `FileCheck`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
## Risks

- Hard-coded addresses and section placements make this sensitive to layout algorithm changes.
- Thumb state bit handling and interworking thunk selection are easy regression points.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-fix-cortex-a8-toolarge.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 5 CHECK expectation lines, giving detailed regression coverage.
