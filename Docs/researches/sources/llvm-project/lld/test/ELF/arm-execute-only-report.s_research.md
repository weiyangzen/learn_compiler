# Research: sources/llvm-project/lld/test/ELF/arm-execute-only-report.s

## Purpose

Covers negative or reporting paths where invalid input should produce a stable diagnostic for execute-only section flags and literal-placement diagnostics.

- Source length: 40 lines.
- Primary topic tags: execute-only section flags and literal-placement diagnostics.
- Representative local labels/functions: `_start`, `foo`, `bar`.
- Observed mechanisms: checks diagnostic text for warnings or errors; uses FileCheck prefixes to pin output shape.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.text`, `.text.foo`, `.text.bar`
- declared global/weak symbols include `_start`, `foo`, `bar`
## Control Flow

- Assembler/linker flow has 7 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Check prefixes separate scenarios: `WARNING`, `ERROR`.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7`
- tool pipeline: `llvm-mc`, `ld.lld`, `FileCheck`, `not`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
## Risks

- Diagnostic text is part of the contract and may need coordinated test updates if wording changes.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-execute-only-report.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 16 CHECK expectation lines, giving detailed regression coverage.
- Negative RUN lines are expected to fail and are validated through captured stderr diagnostics.
