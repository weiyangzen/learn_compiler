# Research: sources/llvm-project/lld/test/COFF/pdb-empty-sec.s

## Purpose
Exercises PDB debug-info emission for COFF links, including publics, FPO/frame data, global symbol GC, heap allocation sites, imports, and inlinee line records.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-filetype=obj`, `-triple=x86_64-windows`, `-o`, `-dll`, `-noentry`, `-debug`, `-out:`, `-publics`.
- Named symbols under test include `sym`, `func`.
- COFF/PE sections or records referenced include `.obj`, `.dll`, `.pdb`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.
- The debug data structures are CodeView/PDB streams such as publics, globals, frame data, inlinee lines, and symbol records.

## Control Flow
- The lit flow starts by assembling this source into one or more COFF objects with `llvm-mc`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `FileCheck`, `llvm-pdbutil`.
- Target triples include `x86_64-windows`.

## Integration Points
- Integrates with CodeView/PDB generation, debug section retention, and debug symbol filtering after GC or import resolution.

## Risks
- PDB expectations can drift when CodeView record layout, section indices, GC filtering, or debug path handling changes.

## Test and Build Signals
- The file contains 3 RUN directive(s); the first directive is `llvm-mc -filetype=obj -triple=x86_64-windows %s -o %t.obj`.
- The file contains 5 FileCheck expectation line(s); representative checks include `CHECK:       Records`; `CHECK-NEXT:       0 | S_PUB32 [size = 20] `func``; `CHECK-NEXT:           flags = none, addr = 0001:0000`.
- The test declares lit requirements: `// REQUIRES: x86`.
