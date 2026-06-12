# Research: sources/llvm-project/lld/test/ELF/arm-cmse-diagnostics.s

## Purpose

Exercises expected linker diagnostics and rejection paths for CMSE secure gateway and import-library behavior.

- Source length: 281 lines.
- Primary topic tags: CMSE secure gateway and import-library behavior; Thumb instruction, relocation, or interworking behavior.
- Representative local labels/functions: `entry_not_absolute`, `invalid_7`, `__acle_se_invalid_8`, `invalid_11`, `__acle_se_invalid_12`.
- Observed mechanisms: checks diagnostic text for warnings or errors; uses FileCheck prefixes to pin output shape; verifies ELF sections, symbols, headers, or relocations; uses embedded split-file inputs or linker scripts; mixes ARM and Thumb assembly directives.

## Important APIs

- lit `RUN:` lines are the executable specification for assembling, linking, and checking this case
- ELF sections/data structures under test include `nonthumb`
- declared global/weak symbols include `entry_not_absolute`, `entry_not_function`, `entry_not_thumb`, `entry5_incorrect_size`, `entry6_duplicate`, `entry7_duplicate`, `invalid_7`, `__acle_se_invalid_7`, `__acle_se_invalid_8`, `invalid_9`, `__acle_se_invalid_9`, `__acle_se_invalid_10`, ...
- typed symbols include `entry_not_absolute:%STT_FUNC`, `entry_not_external:%STT_FUNC`, `entry_not_function:%STT_NOTYPE`, `entry_not_thumb:%STT_FUNC`, `entry5_incorrect_size:%STT_FUNC`, `entry6_duplicate:%STT_FUNC`, `entry7_duplicate:%STT_FUNC`, `invalid_7:%function`, ...
- CMSE structures: secure gateway stubs in `.gnu.sgstubs`, `__acle_se_*` symbols, and import-library ABS entries
## Control Flow

- Assembler/linker flow has 46 RUN commands: create object inputs, link with lld under the tested mode, then inspect output with objdump/readelf/readobj and FileCheck.
- Important linker modes/options exercised: `--cmse-implib`, `--in-implib`, `--out-implib`, `-pie`, `--section-start`, `--image-base`, `--script`.
- Check prefixes separate scenarios: `ERR_IMPLIB`, `ERR_MULT_INIMPLIB`, `ERR_IN_IMPLIB`, `ERR_OUT_IMPLIB`, `ERR_ARCH`, `ERR_ADDR`, `ERR_NOADDR`, `ADDRCMDLINE`, `ADDRLNKSCRIPT`, `ERR_SYMATTR`, ... .
- Embedded split-file blocks define separate assembly files, import libraries, or linker scripts used by the RUN lines.
## Dependencies

- lit requirement: `arm`
- assembled or inspected for triples: `thumbv8m.base`, `thumbv8m.main`, `thumbv8.1m.main`, `thumbv9a`, `armv7-m`, `armv8-m`, ...
- tool pipeline: `split-file`, `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `llvm-readelf`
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
- Thumb state bit handling and interworking thunk selection are easy regression points.
- Diagnostic text is part of the contract and may need coordinated test updates if wording changes.
## Test Signals

- Build/test signal is the lit test itself: `sources/llvm-project/lld/test/ELF/arm-cmse-diagnostics.s` under the `arm` requirement when present.
- Success requires every RUN pipeline to complete and each FileCheck prefix to match.
- The file contains approximately 76 CHECK expectation lines, giving detailed regression coverage.
- Negative RUN lines are expected to fail and are validated through captured stderr diagnostics.
