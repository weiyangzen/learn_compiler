# Research: sources/llvm-project/lld/test/ELF/arm-target2.s

## Purpose

Validates ARM ELF linker behavior for GOT addressing and dynamic data relocation behavior, ARM TARGET1/TARGET2 relocation policy.

- Source length: 60 lines.
- Primary topic tags: GOT addressing and dynamic data relocation behavior; ARM TARGET1/TARGET2 relocation policy.
- Representative local labels/functions: `_start`, `__gxx_personality_v0`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly; uses EHABI unwind directives such as `.fnstart`, `.cantunwind`, or `.handlerdata`.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- declared global/weak symbols include `_start`, `__gxx_personality_v0`
- typed symbols include `function:%function`
- relocation names checked or emitted include `R_ARM_TARGET2`, `R_ARM_ABS32`, `R_ARM_REL32`, `R_ARM_GOT_PREL`
## Control Flow

- Assembler/linker flow has 9 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `--target2=abs`, `--target2=rel`.
- Check prefixes separate scenarios: `CHECK-ABS`, `CHECK-REL`.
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
- Relocation spelling and classification must stay aligned with ARM ELF ABI expectations and LLVM printer output.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-target2.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 24 CHECK expectation lines, giving detailed regression coverage.
- Relocation validation is visible through readobj/readelf output and named `R_ARM_*` checks.
