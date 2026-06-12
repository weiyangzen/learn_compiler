# Research: sources/llvm-project/lld/test/ELF/arm-exidx-synthetic-link.s

## Purpose

Validates lld handling of ARM `.ARM.exidx` unwind entries for this specific ordering, merging, relocation, or output-shaping scenario.

- Source length: 37 lines.
- Primary topic tags: ARM exception index unwind table handling.
- Representative local labels/functions: `f1`, `f2`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies ELF sections, symbols, headers, or relocations; uses EHABI unwind directives such as `.fnstart`, `.cantunwind`, or `.handlerdata`.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.text.1`, `.text.2`
- declared global/weak symbols include `f1`, `f2`
- typed symbols include `f1:%function`, `f2:%function`
- EHABI data structures: `.ARM.exidx`, optional `.ARM.extab`, link-order associations, and sentinel entries
## Control Flow

- Assembler/linker flow has 3 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `-shared`.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7a-none-linux-gnueabi`
- tool pipeline: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-readelf/readobj as the observable interface for ELF metadata, relocations, and program headers.
## Risks

- FileCheck sequencing is intentionally strict; address, padding, or thunk-layout changes can break the test even when behavior is broadly similar.
- `.ARM.exidx` tests are sensitive to deduplication, sentinel insertion, link-order sorting, garbage collection, and relocatable-link behavior.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-exidx-synthetic-link.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 16 CHECK expectation lines, giving detailed regression coverage.
