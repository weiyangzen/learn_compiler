# Research: sources/llvm-project/lld/test/ELF/arm-execute-only-mixed.s

## Purpose

Validates ARM ELF linker behavior for execute-only section flags and literal-placement diagnostics.

- Source length: 55 lines.
- Primary topic tags: execute-only section flags and literal-placement diagnostics.
- Representative local labels/functions: `_start`, `foo`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies ELF sections, symbols, headers, or relocations; uses embedded split-file inputs or linker scripts.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.text`, `.foo`
- declared global/weak symbols include `_start`, `foo`
## Control Flow

- Assembler/linker flow has 12 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Check prefixes separate scenarios: `CHECK-XO`, `CHECK-MERGED`, `CHECK-SEPARATE`.
- Embedded split-file blocks define separate assembly files, import libraries, or linker scripts used by the RUN lines.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7`
- tool pipeline: `split-file`, `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-readelf/readobj as the observable interface for ELF metadata, relocations, and program headers.
## Risks

- Main risk is accidental drift between lld ARM backend output and the fixed FileCheck expectations.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-execute-only-mixed.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 27 CHECK expectation lines, giving detailed regression coverage.
