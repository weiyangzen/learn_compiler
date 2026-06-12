# Research: sources/llvm-project/lld/test/ELF/arm-thumb-condbranch-thunk.s

## Purpose

Validates ARM ELF linker behavior for Thumb instruction, relocation, or interworking behavior.

- Source length: 108 lines.
- Primary topic tags: Thumb instruction, relocation, or interworking behavior.
- Representative local labels/functions: `_start`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly; mixes ARM and Thumb assembly directives.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.text.\suff\()`
- declared global/weak symbols include `tfunc\suff\()`, `_start`
- typed symbols include `tfunc\suff\():%function`
## Control Flow

- Assembler/linker flow has 9 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Check prefixes separate scenarios: `CHECK1`, `CHECK2`, `CHECK3`, `CHECK4`, `CHECK5`, `CHECK6`, `CHECK7`.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `thumbv7a-none-linux-gnueabi`
- tool pipeline: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-objdump disassembly as the observable interface for generated code and thunk layouts.
## Risks

- Thumb state bit handling and interworking thunk selection are easy regression points.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-thumb-condbranch-thunk.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 38 CHECK expectation lines, giving detailed regression coverage.
