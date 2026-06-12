# Research: sources/llvm-project/lld/test/COFF/icf-safe.s

## Purpose
Tests identical code folding decisions and their interaction with associative sections, unwind metadata, vtables, exports, executable output, and safe ICF constraints.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-filetype=obj`, `-triple=x86_64-pc-win32`, `-o`, `/dll`, `/noentry`, `/out:`, `/verbose`, `/opt:noref`, `/export:g3`, `/export:g4`.
- Named symbols under test include `g1`, `g2`, `g3`, `g4`, `f1`, `f2`, `f3`, `f4`.
- COFF/PE sections or records referenced include `.obj`, `.s`, `.dll`, `.rdata`, `.addrsig`, `.addrsig_sym`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.
- The relevant PE structures are the export directory and the import library records emitted for exported symbols.
- The test is sensitive to lld section graph equivalence classes used by identical code folding and associative section retention.

## Control Flow
- The lit flow starts by assembling this source into one or more COFF objects with `llvm-mc`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- Observed FileCheck prefixes include `CHECK-NOT`, `CHECK`, `CHECK-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `FileCheck`, `opt`.
- Target triples include `x86_64-pc-win32`.
- External test inputs referenced from this file include `%S/Inputs/icf-safe.s`.

## Integration Points
- Integrates with lld COFF export parsing, export table layout, import-library writer behavior, and symbol decoration logic.
- Integrates with mark-live garbage collection, associative COMDAT handling, and identical code folding decisions.

## Risks
- ICF can over-fold if associative metadata, unwind records, exported symbols, or vtable identity constraints are not included in equivalence decisions.

## Test and Build Signals
- The file contains 5 RUN directive(s); the first directive is `llvm-mc -filetype=obj -triple=x86_64-pc-win32 %s -o %t1.obj`.
- The file contains 8 FileCheck expectation line(s); representative checks include `CHECK-NOT:  Selected`; `CHECK:      Selected f1`; `CHECK-NEXT:   Removed f2`.
- The test declares lit requirements: `# REQUIRES: x86`.
