# Research: sources/llvm-project/lld/test/ELF/arm-thumb-interwork-thunk.s

## Purpose

Validates ARM/Thumb state transitions and linker-generated interworking thunks for the architecture mode covered by the test.

- Source length: 357 lines.
- Primary topic tags: Thumb instruction, relocation, or interworking behavior; PLT/GOT generation and relocation behavior; GOT addressing and dynamic data relocation behavior.
- Representative local labels/functions: `thumb_callee1`, `arm_callee1`, `arm_caller`, `thumb_caller`, `thumb_callee2`, `thumb_callee3`, `arm_callee2`, `arm_callee3`, `_start`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly; verifies ELF sections, symbols, headers, or relocations; mixes ARM and Thumb assembly directives.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.R_ARM_JUMP24_callee_low`, `.R_ARM_THM_JUMP_callee_low`, `.arm_caller`, `.thumb_caller`, `.R_ARM_JUMP24_callee_high`, `.R_ARM_THM_JUMP_callee_high`
- declared global/weak symbols include `thumb_callee1`, `arm_callee1`, `arm_caller`, `thumb_caller`, `thumb_callee2`, `thumb_callee3`, `arm_callee2`, `arm_callee3`, `_start`
- typed symbols include `thumb_callee1:%function`, `arm_callee1:%function`, `arm_caller:%function`, `thumb_caller:%function`, `thumb_callee2:%function`, `thumb_callee3:%function`, `arm_callee2:%function`, `arm_callee3:%function`, ...
- relocation names checked or emitted include `R_ARM_JUMP24_`, `R_ARM_THM_JUMP_`, `R_ARM_JUMP_SLOT`
- dynamic linking structures: `.plt`, `.got.plt`, `.rel.plt`, and PLT/GOT slot relocations
## Control Flow

- Assembler/linker flow has 20 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `--script`, `-pie`, `-r`.
- Check prefixes separate scenarios: `CHECK-THUMB`, `CHECK-ARM`.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7a-none-linux-gnueabi`
- tool pipeline: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `llvm-readobj`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-objdump disassembly as the observable interface for generated code and thunk layouts.
- Uses llvm-readelf/readobj as the observable interface for ELF metadata, relocations, and program headers.
## Risks

- Hard-coded addresses and section placements make this sensitive to layout algorithm changes.
- Relocation spelling and classification must stay aligned with ARM ELF ABI expectations and LLVM printer output.
- Thumb state bit handling and interworking thunk selection are easy regression points.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-thumb-interwork-thunk.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 232 CHECK expectation lines, giving detailed regression coverage.
- Relocation validation is visible through readobj/readelf output and named `R_ARM_*` checks.
