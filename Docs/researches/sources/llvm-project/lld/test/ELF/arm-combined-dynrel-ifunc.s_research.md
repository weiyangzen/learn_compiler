# Research: sources/llvm-project/lld/test/ELF/arm-combined-dynrel-ifunc.s

## Purpose

Validates ARM ELF linker behavior for GNU ifunc symbol, PLT, and dynamic relocation behavior, PLT/GOT generation and relocation behavior.

- Source length: 50 lines.
- Primary topic tags: GNU ifunc symbol, PLT, and dynamic relocation behavior; PLT/GOT generation and relocation behavior.
- Representative local labels/functions: `indirect`, `main`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies ELF sections, symbols, headers, or relocations.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- declared global/weak symbols include `indirect`, `bar2`, `_start`
- typed symbols include `indirect:%gnu_indirect_function`, `_start:%function`
- dynamic linking structures: `.plt`, `.got.plt`, `.rel.plt`, and PLT/GOT slot relocations
## Control Flow

- Assembler/linker flow has 9 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `--script`.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7a-linux-gnueabihf`
- tool pipeline: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`
- external test inputs/macros: `%p/Inputs/arm-shared.s`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-readelf/readobj as the observable interface for ELF metadata, relocations, and program headers.
- Couples to shared test input files or macros, so changes to those inputs can affect this report target.
## Risks

- FileCheck sequencing is intentionally strict; address, padding, or thunk-layout changes can break the test even when behavior is broadly similar.
- Hard-coded addresses and section placements make this sensitive to layout algorithm changes.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-combined-dynrel-ifunc.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 21 CHECK expectation lines, giving detailed regression coverage.
