# Research: sources/llvm-project/lld/test/ELF/arm-thumb-interwork-shared.s

## Purpose

Validates ARM/Thumb state transitions and linker-generated interworking thunks for the architecture mode covered by the test.

- Source length: 59 lines.
- Primary topic tags: Thumb instruction, relocation, or interworking behavior; PLT/GOT generation and relocation behavior.
- Representative local labels/functions: `sym1`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- declared global/weak symbols include `sym1`, `elsewhere`, `weakref`
- dynamic linking structures: `.plt`, `.got.plt`, `.rel.plt`, and PLT/GOT slot relocations
## Control Flow

- Assembler/linker flow has 3 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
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

- FileCheck sequencing is intentionally strict; address, padding, or thunk-layout changes can break the test even when behavior is broadly similar.
- Thumb state bit handling and interworking thunk selection are easy regression points.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-thumb-interwork-shared.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 44 CHECK expectation lines, giving detailed regression coverage.
