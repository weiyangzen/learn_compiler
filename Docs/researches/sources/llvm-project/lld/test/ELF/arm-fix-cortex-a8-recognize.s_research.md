# Research: sources/llvm-project/lld/test/ELF/arm-fix-cortex-a8-recognize.s

## Purpose

Checks recognition and patching decisions for the ARM Cortex-A8 branch erratum sequence.

- Source length: 211 lines.
- Primary topic tags: Thumb instruction, relocation, or interworking behavior; Cortex-A8 branch erratum recognition and patch thunk behavior.
- Representative local labels/functions: `_start`, `target`, `target2`, `target3`, `target4`, `target5`, `target6`, `target7`, `target8`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly; mixes ARM and Thumb assembly directives.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.text.0`, `.text.1`, `.text.2`, `.text.3`, `.text.4`, `.text.5`, `.text.6`, `.text.7`
- declared global/weak symbols include `_start`, `target`, `target5`, `target6`, `target7`, `target8`
- typed symbols include `_start:%function`, `target:%function`, `target2:%function`, `target3:%function`, `target4:%function`, `target5:%function`, `target6:%function`, `target7:%function`, ...
## Control Flow

- Assembler/linker flow has 13 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `--fix-cortex-a8`, `-r`.
- Check prefixes separate scenarios: `CHECK-PATCHES`, `CALLSITE1`, `CALLSITE2`, `CALLSITE3`, `CALLSITE4`, `CALLSITE5`, `CALLSITE6`, `CALLSITE7`, `CALLSITE8`, `CHECK-RELOCATABLE-LLD`, ... .
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7a-linux-gnueabihf`
- tool pipeline: `llvm-mc`, `ld.lld`, `FileCheck`, `llvm-objdump`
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

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-fix-cortex-a8-recognize.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 66 CHECK expectation lines, giving detailed regression coverage.
