# Research: sources/llvm-project/lld/test/ELF/arm-exidx-gc.s

## Purpose

Validates lld handling of ARM `.ARM.exidx` unwind entries for this specific ordering, merging, relocation, or output-shaping scenario.

- Source length: 126 lines.
- Primary topic tags: ARM exception index unwind table handling.
- Representative local labels/functions: `func1`, `unusedfunc1`, `func2`, `unusedfunc2`, `__gxx_personality_v0`, `__gxx_personality_v1`, `__aeabi_unwind_cpp_pr0`, `_start`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly; uses EHABI unwind directives such as `.fnstart`, `.cantunwind`, or `.handlerdata`.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.text.func1`, `.text.unusedfunc1`, `.text.func2`, `.text.unusedfunc2`, `.text.__gcc_personality_v0`, `.text.__gcc_personality_v1`, `.text.__aeabi_unwind_cpp_pr0`
- declared global/weak symbols include `func1`, `unusedfunc1`, `func2`, `unusedfunc2`, `__gxx_personality_v0`, `__gxx_personality_v1`, `__aeabi_unwind_cpp_pr0`, `_start`
- EHABI data structures: `.ARM.exidx`, optional `.ARM.extab`, link-order associations, and sentinel entries
## Control Flow

- Assembler/linker flow has 4 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `--gc-sections`, `--no-merge-exidx-entries`.
- Check prefixes separate scenarios: `CHECK-EXIDX`.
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
- `.ARM.exidx` tests are sensitive to deduplication, sentinel insertion, link-order sorting, garbage collection, and relocatable-link behavior.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-exidx-gc.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 28 CHECK expectation lines, giving detailed regression coverage.
