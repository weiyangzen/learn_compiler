# Research: sources/llvm-project/lld/test/COFF/pdb-import-gc.yaml

## Purpose
Exercises PDB debug-info emission for COFF links, including publics, FPO/frame data, global symbol GC, heap allocation sites, imports, and inlinee line records.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-o`, `-debug`, `-entry:main`, `-nodefaultlib`, `-opt:ref`, `-out:`, `-pdb:`, `-globals`, `-symbols`.
- COFF/PE sections or records referenced include `.obj`, `.lib`, `.exe`, `.pdb`, `.yaml`, `.tmp`, `.debug$S`, `__imp___wc_mb_cur`.
- The source uses YAML COFF object modeling (`--- !COFF`) to spell machine headers, sections, symbols, relocations, and raw section data precisely.
- The debug data structures are CodeView/PDB streams such as publics, globals, frame data, inlinee lines, and symbol records.

## Control Flow
- The lit flow starts by materializing the YAML COFF description with `yaml2obj`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `yaml2obj`, `FileCheck`, `opt`, `llvm-pdbutil`, `cat`.
- External test inputs referenced from this file include `%S/Inputs/pdb-import-gc.lib`.

## Integration Points
- Integrates with import-library reading/writing and PE import directory construction.
- Integrates with mark-live garbage collection, associative COMDAT handling, and identical code folding decisions.
- Integrates with CodeView/PDB generation, debug section retention, and debug symbol filtering after GC or import resolution.

## Risks
- PDB expectations can drift when CodeView record layout, section indices, GC filtering, or debug path handling changes.
- YAML object tests encode raw COFF details directly; small structural changes can move offsets or diagnostics without changing source-level intent.

## Test and Build Signals
- The file contains 4 RUN directive(s); the first directive is `yaml2obj %s -o %t.obj`.
- The file contains 9 FileCheck expectation line(s); representative checks include `CHECK:                             Global Symbols`; `CHECK-NEXT: ============================================================`; `CHECK-NEXT:   Records`.
