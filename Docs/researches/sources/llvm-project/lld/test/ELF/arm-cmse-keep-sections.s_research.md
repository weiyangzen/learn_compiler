# Research: sources/llvm-project/lld/test/ELF/arm-cmse-keep-sections.s

## Purpose

Checks that CMSE-related sections and generated secure gateway material survive section garbage collection when required.

- Source length: 55 lines.
- Primary topic tags: CMSE secure gateway and import-library behavior; Thumb instruction, relocation, or interworking behavior.
- Representative local labels/functions: `secure_entry`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies generated code through disassembly; verifies ELF sections, symbols, headers, or relocations; uses embedded split-file inputs or linker scripts; mixes ARM and Thumb assembly directives.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `SECURE1`, `SECURE2`
- declared global/weak symbols include `secure_entry`
- CMSE structures: secure gateway stubs in `.gnu.sgstubs`, `__acle_se_*` symbols, and import-library ABS entries
## Control Flow

- Assembler/linker flow has 6 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `--gc-sections`, `--cmse-implib`, `--out-implib`, `--section-start`, `--image-base`.
- Check prefixes separate scenarios: `DISS`.
- Embedded split-file blocks define separate assembly files, import libraries, or linker scripts used by the RUN lines.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `thumbv8m.main`
- tool pipeline: `split-file`, `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `llvm-objdump`
- external test inputs/macros: `arm-cmse-macros.s`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-objdump disassembly as the observable interface for generated code and thunk layouts.
- Uses llvm-readelf/readobj as the observable interface for ELF metadata, relocations, and program headers.
- Couples to shared test input files or macros, so changes to those inputs can affect this report target.
## Risks

- FileCheck sequencing is intentionally strict; address, padding, or thunk-layout changes can break the test even when behavior is broadly similar.
- Hard-coded addresses and section placements make this sensitive to layout algorithm changes.
- CMSE import-library tests are sensitive to symbol binding, Thumb-bit addresses, secure gateway sizes, and old-library address preservation.
- Thumb state bit handling and interworking thunk selection are easy regression points.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-cmse-keep-sections.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 22 CHECK expectation lines, giving detailed regression coverage.
