# Research: sources/llvm-project/lld/test/ELF/arm-symbol-ordering-file.s

## Purpose

Validates ARM ELF linker behavior for ARM ELF linker conformance for the named relocation or ABI case.

- Source length: 71 lines.
- Primary topic tags: ARM ELF linker conformance for the named relocation or ABI case.
- Representative local labels/functions: `unordered1`, `unordered2`, `unordered3`, `unordered4`, `ordered`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; uses embedded split-file inputs or linker scripts.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `.foo`, `.bar`
## Control Flow

- Assembler/linker flow has 12 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `--symbol-ordering-file`.
- Check prefixes separate scenarios: `SMALL`, `LARGE`.
- Embedded split-file blocks define separate assembly files, import libraries, or linker scripts used by the RUN lines.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `armv7-unknown-linux`
- tool pipeline: `split-file`, `llvm-mc`, `ld.lld`, `FileCheck`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
## Risks

- Main risk is accidental drift between lld ARM backend output and the fixed FileCheck expectations.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-symbol-ordering-file.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
