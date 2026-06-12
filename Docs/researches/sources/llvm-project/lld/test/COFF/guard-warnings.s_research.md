# Research: sources/llvm-project/lld/test/COFF/guard-warnings.s

## Purpose
Exercises Control Flow Guard related load-config metadata, including longjmp tables, EH continuation tables, warnings, thunk alignment, and LTO-discovered address-taken functions.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-o`, `/out:`, `/dll`, `/export:exportfn1`, `/implib:`, `-triple`, `-filetype=obj`, `-guard:cf`, `-out:`, `-entry:main`.
- Named symbols under test include `@feat.00`, `feat.00`, `main`, `_load_config_used`.
- COFF/PE sections or records referenced include `.yaml`, `.obj`, `.dll`, `.lib`, `.s`, `.exe`, `.p2align`, `.gfids$y`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.
- The relevant PE data structure is the load-config directory, including CFG tables such as GuardFidTable, GuardIatTable, longjmp, or EH continuation arrays.
- The relevant PE structures are the export directory and the import library records emitted for exported symbols.

## Control Flow
- The lit flow starts by materializing the YAML COFF description with `yaml2obj`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `yaml2obj`, `llvm-readobj`, `FileCheck`, `split-file`, `not`, `sed`, `cat`.
- Target triples include `x86_64-windows-msvc`.
- External test inputs referenced from this file include `%p/Inputs/export.yaml`.

## Integration Points
- Integrates with lld COFF export parsing, export table layout, import-library writer behavior, and symbol decoration logic.
- Integrates with import-library reading/writing and PE import directory construction.
- Integrates with PE load-config emission and Control Flow Guard metadata collection from object sections and LTO outputs.

## Risks
- CFG table entries are address-sensitive; GC, ICF, thunk insertion, relocation width, and table alignment can silently produce invalid load-config metadata.

## Test and Build Signals
- The file contains 20 RUN directive(s); the first directive is `yaml2obj %p/Inputs/export.yaml -o %basename_t-exp.obj`.
- The file contains 33 FileCheck expectation line(s); representative checks include `CHECK: ImageBase: 0x140000000`; `CHECK: LoadConfig [`; `CHECK:   SEHandlerTable: 0x0`.
- The test declares lit requirements: `# REQUIRES: x86`.
