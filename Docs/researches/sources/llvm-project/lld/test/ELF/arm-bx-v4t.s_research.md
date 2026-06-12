# Research: sources/llvm-project/lld/test/ELF/arm-bx-v4t.s

## Purpose

Validates ARM/Thumb state transitions and linker-generated interworking thunks for the architecture mode covered by the test.

- Source length: 227 lines.
- Primary topic tags: Thumb instruction, relocation, or interworking behavior.
- Representative local labels/functions: `_start`, `target`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly; uses embedded split-file inputs or linker scripts; mixes ARM and Thumb assembly directives.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.low`, `.high`
- declared global/weak symbols include `_start`, `target`
- typed symbols include `_start:%function`, `target:%function`
## Control Flow

- Assembler/linker flow has 19 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `--script`, `-pie`.
- Check prefixes separate scenarios: `FAR`, `NEAR`, `FAR-PIE`, `NEAR-PIE`, `FAR-EB`, `NEAR-EB`, `FAR-EB-PIE`, `NEAR-EB-PIE`.
- Embedded split-file blocks define separate assembly files, import libraries, or linker scripts used by the RUN lines.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv4t-none-linux-gnueabi`, `armv4teb-none-linux-gnueabi`
- tool pipeline: `split-file`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-objdump disassembly as the observable interface for generated code and thunk layouts.
## Risks

- Hard-coded addresses and section placements make this sensitive to layout algorithm changes.
- Thumb state bit handling and interworking thunk selection are easy regression points.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-bx-v4t.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 172 CHECK expectation lines, giving detailed regression coverage.
