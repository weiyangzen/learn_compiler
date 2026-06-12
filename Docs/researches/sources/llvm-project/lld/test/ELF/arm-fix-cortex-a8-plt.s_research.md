# Research: sources/llvm-project/lld/test/ELF/arm-fix-cortex-a8-plt.s

## Purpose

Checks recognition and patching decisions for the ARM Cortex-A8 branch erratum sequence.

- Source length: 39 lines.
- Primary topic tags: Thumb instruction, relocation, or interworking behavior; PLT/GOT generation and relocation behavior; Cortex-A8 branch erratum recognition and patch thunk behavior.
- Representative local labels/functions: `source`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly; mixes ARM and Thumb assembly directives.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- declared global/weak symbols include `external`, `source`
- typed symbols include `external:%function`
- dynamic linking structures: `.plt`, `.got.plt`, `.rel.plt`, and PLT/GOT slot relocations
## Control Flow

- Assembler/linker flow has 8 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `--fix-cortex-a8`, `--script`.
- Check prefixes separate scenarios: `CHECK-PLT`.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7a-linux-gnueabihf`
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

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-fix-cortex-a8-plt.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 17 CHECK expectation lines, giving detailed regression coverage.
