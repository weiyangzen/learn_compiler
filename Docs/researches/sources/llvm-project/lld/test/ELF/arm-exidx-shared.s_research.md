# Research: sources/llvm-project/lld/test/ELF/arm-exidx-shared.s

## Purpose

Validates lld handling of ARM `.ARM.exidx` unwind entries for this specific ordering, merging, relocation, or output-shaping scenario.

- Source length: 45 lines.
- Primary topic tags: ARM exception index unwind table handling; PLT/GOT generation and relocation behavior.
- Representative local labels/functions: `func1`, `func2`, `__aeabi_unwind_cpp_pr0`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly; verifies ELF sections, symbols, headers, or relocations; uses EHABI unwind directives such as `.fnstart`, `.cantunwind`, or `.handlerdata`.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.text.func1`, `.text.func2`, `.text.__aeabi_unwind_cpp_pr0`
- declared global/weak symbols include `func1`, `func2`, `__aeabi_unwind_cpp_pr0`
- relocation names checked or emitted include `R_ARM_PREL31`, `R_ARM_NONE`, `R_ARM_JUMP_SLOT`
- dynamic linking structures: `.plt`, `.got.plt`, `.rel.plt`, and PLT/GOT slot relocations
## Control Flow

- Assembler/linker flow has 4 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Check prefixes separate scenarios: `CHECK-EXTAB`.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7a-none-linux-gnueabi`
- tool pipeline: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-objdump`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-objdump disassembly as the observable interface for generated code and thunk layouts.
- Uses llvm-readelf/readobj as the observable interface for ELF metadata, relocations, and program headers.
## Risks

- FileCheck sequencing is intentionally strict; address, padding, or thunk-layout changes can break the test even when behavior is broadly similar.
- Relocation spelling and classification must stay aligned with ARM ELF ABI expectations and LLVM printer output.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-exidx-shared.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 10 CHECK expectation lines, giving detailed regression coverage.
- Relocation validation is visible through readobj/readelf output and named `R_ARM_*` checks.
