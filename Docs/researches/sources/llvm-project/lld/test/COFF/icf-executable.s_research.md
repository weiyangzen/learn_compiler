# Research: sources/llvm-project/lld/test/COFF/icf-executable.s

## Purpose
Tests identical code folding decisions and their interaction with associative sections, unwind metadata, vtables, exports, executable output, and safe ICF constraints.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-triple=x86_64-windows-msvc`, `-filetype=obj`, `-o`, `-entry:main`, `-out:`, `-verbose`.
- Named symbols under test include `main`, `f2`.
- COFF/PE sections or records referenced include `.obj`, `.exe`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.

## Control Flow
- The lit flow starts by assembling this source into one or more COFF objects with `llvm-mc`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- Observed FileCheck prefixes include `CHECK`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `FileCheck`.
- Target triples include `x86_64-windows-msvc`.

## Integration Points
- Integrates with mark-live garbage collection, associative COMDAT handling, and identical code folding decisions.

## Risks
- ICF can over-fold if associative metadata, unwind records, exported symbols, or vtable identity constraints are not included in equivalence decisions.

## Test and Build Signals
- The file contains 2 RUN directive(s); the first directive is `llvm-mc -triple=x86_64-windows-msvc %s -filetype=obj -o %t.obj`.
- The file contains 2 FileCheck expectation line(s); representative checks include `CHECK: Selected internal`; `CHECK:   Removed f2`.
- The test declares lit requirements: `# REQUIRES: x86`.
