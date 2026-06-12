# Research: sources/llvm-project/lld/test/ELF/aarch64-feature-gcs.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-feature-gcs.s` is an LLVM lld ELF lit test for AArch64 Guarded Control Stack GNU property propagation. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: # Test the Guarded Control Stack (GCS) feature; # gcs-report should report any input files that don't have the gcs property; # gcs-report-dynamic should report any dynamic objects that does not have the gcs property. This also ensures the inhertance from gcs-report is working correctly.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `split-file`, `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `count`, `not`.
- Symbol fixtures include `_start`, `f1`, `f2`, `f3` plus local labels used by the assembly body.
- Section fixtures exercise `.note.gnu.property`.
- `split-file` subfiles: `f1-s.s`, `f2.s`, `f2-s.s`, `f3.s`, `f3-s.s`.
- FileCheck prefixes used for expected output include `REPORT-GCS-WARN-F2`, `REPORT-GCS-WARN-F3`, `REPORT-BTI-GCS-WARN-F3`, `GCS`, `REPORT-GCS-WARN-F2-NOT`, `REPORT-GCS-WARN-F3-NOT`, `REPORT-BTI-GCS-WARN-F3-NOT`, `REPORT-WARN`, `REPORT-ERROR`, `REPORT-WARN-NOT`.
- Topic-specific data includes `GCS`, `BTI` markers, relocation modifiers, note bits, or output labels.

## Control Flow

The test first expands embedded `#---` fixtures with `split-file`, creating separate object, linker-script, version-script, or shared-library inputs. It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Negative paths are wrapped in `not` and checked for exact diagnostics rather than producing a usable output file. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- `split-file`
- `llvm-mc`
- `ld.lld`
- `llvm-readelf`
- `FileCheck`
- `count`
- `not`
- lld ELF driver
- GNU property note parsing/merging

## Integration Points

- AArch64 target backend relocation writer, thunk planner, PLT/GOT/TLS layout, and target-specific diagnostic code.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Object-format readers expose sections, notes, symbols, relocations, dynamic tags, and program headers used as assertions.

## Risks

- Security-property note merging must keep feature bits, warnings, and generated landing pads consistent across regular and shared inputs.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 30 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Expected-failure invocations must fail for the checked reason and avoid extra unchecked diagnostics.
- Some checks use `count 0` to assert absence of notes, warnings, or output records.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
