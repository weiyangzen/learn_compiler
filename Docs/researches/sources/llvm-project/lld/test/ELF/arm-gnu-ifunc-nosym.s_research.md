# Research: sources/llvm-project/lld/test/ELF/arm-gnu-ifunc-nosym.s

## Purpose

Validates ARM ELF linker behavior for GNU ifunc symbol, PLT, and dynamic relocation behavior.

- Source length: 27 lines.
- Primary topic tags: GNU ifunc symbol, PLT, and dynamic relocation behavior.
- Representative local labels/functions: `foo`, `bar`, `_start`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies ELF sections, symbols, headers, or relocations.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- declared global/weak symbols include `foo`, `bar`, `_start`
## Control Flow

- Assembler/linker flow has 3 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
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

- Main risk is accidental drift between lld ARM backend output and the fixed FileCheck expectations.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-gnu-ifunc-nosym.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 8 CHECK expectation lines, giving detailed regression coverage.
