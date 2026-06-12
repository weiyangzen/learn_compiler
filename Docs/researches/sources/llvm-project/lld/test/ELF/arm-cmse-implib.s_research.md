# Research: sources/llvm-project/lld/test/ELF/arm-cmse-implib.s

## Purpose

Validates stable CMSE import-library symbol addresses across old and new secure gateway libraries.

- Source length: 114 lines.
- Primary topic tags: CMSE secure gateway and import-library behavior.
- Representative local labels/functions: `secure_entry`.
- Observed mechanisms: uses FileCheck prefixes to pin output shape; verifies ELF sections, symbols, headers, or relocations; uses embedded split-file inputs or linker scripts.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- declared global/weak symbols include `secure_entry`
- typed symbols include `secure_entry:%function`
- CMSE structures: secure gateway stubs in `.gnu.sgstubs`, `__acle_se_*` symbols, and import-library ABS entries
## Control Flow

- Assembler/linker flow has 8 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `--cmse-implib`, `--out-implib`, `--section-start`, `--image-base`, `--in-implib`.
- Check prefixes separate scenarios: `CHECK1`, `CHECK2`.
- Embedded split-file blocks define separate assembly files, import libraries, or linker scripts used by the RUN lines.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `thumbv8m.base`
- tool pipeline: `split-file`, `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`
- external test inputs/macros: `arm-cmse-macros.s`
## Integration Points

- Integrated through LLVM lit as an lld ELF regression test for ARM targets.
- Depends on llvm-mc to materialize ARM/Thumb object files from the embedded assembly.
- Exercises lld ELF ARM backend decisions for relocations, thunks, sections, symbols, or ABI attributes.
- Uses llvm-readelf/readobj as the observable interface for ELF metadata, relocations, and program headers.
- Couples to shared test input files or macros, so changes to those inputs can affect this report target.
## Risks

- Hard-coded addresses and section placements make this sensitive to layout algorithm changes.
- CMSE import-library tests are sensitive to symbol binding, Thumb-bit addresses, secure gateway sizes, and old-library address preservation.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-cmse-implib.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 63 CHECK expectation lines, giving detailed regression coverage.
