# Research: sources/llvm-project/lld/test/ELF/arm-exidx-relocatable.s

## Purpose

Validates lld handling of ARM `.ARM.exidx` unwind entries for this specific ordering, merging, relocation, or output-shaping scenario.

- Source length: 140 lines.
- Primary topic tags: ARM exception index unwind table handling.
- Representative local labels/functions: `_start`, `f1`, `f2`, `f3`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies ELF sections, symbols, headers, or relocations; uses EHABI unwind directives such as `.fnstart`, `.cantunwind`, or `.handlerdata`.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.text`, `.text.f1`, `.text.f2`
- declared global/weak symbols include `_start`, `f1`, `f2`, `f3`
- EHABI data structures: `.ARM.exidx`, optional `.ARM.extab`, link-order associations, and sentinel entries
## Control Flow

- Assembler/linker flow has 10 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `-r`, `--be8`.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7a-none-linux-gnueabi`, `armv7aeb-none-linux-gnueabi`
- tool pipeline: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`
- external test inputs/macros: `%S/Inputs/arm-exidx-cantunwind.s`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-readelf/readobj as the observable interface for ELF metadata, relocations, and program headers.
- Couples to shared test input files or macros, so changes to those inputs can affect this report target.
## Risks

- FileCheck sequencing is intentionally strict; address, padding, or thunk-layout changes can break the test even when behavior is broadly similar.
- `.ARM.exidx` tests are sensitive to deduplication, sentinel insertion, link-order sorting, garbage collection, and relocatable-link behavior.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-exidx-relocatable.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 83 CHECK expectation lines, giving detailed regression coverage.
