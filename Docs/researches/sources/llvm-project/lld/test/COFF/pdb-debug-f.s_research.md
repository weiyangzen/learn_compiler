# Research: sources/llvm-project/lld/test/COFF/pdb-debug-f.s

## Purpose
Exercises PDB debug-info emission for COFF links, including publics, FPO/frame data, global symbol GC, heap allocation sites, imports, and inlinee line records.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-triple=i386-pc-win32`, `-filetype=obj`, `-o`, `-safeseh:no`, `/subsystem:console`, `/debug`, `/nodefaultlib`, `/entry:foo`, `/out:`, `/pdb:`.
- Named symbols under test include `_foo`.
- COFF/PE sections or records referenced include `.obj`, `.exe`, `.pdb`, `.debug$F`, `.short`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.
- The debug data structures are CodeView/PDB streams such as publics, globals, frame data, inlinee lines, and symbol records.

## Control Flow
- The lit flow starts by assembling this source into one or more COFF objects with `llvm-mc`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `FileCheck`, `llvm-pdbutil`.
- Target triples include `i386-pc-win32`.

## Integration Points
- Integrates with CodeView/PDB generation, debug section retention, and debug symbol filtering after GC or import resolution.

## Risks
- PDB expectations can drift when CodeView record layout, section indices, GC filtering, or debug path handling changes.

## Test and Build Signals
- The file contains 3 RUN directive(s); the first directive is `llvm-mc -triple=i386-pc-win32 -filetype=obj -o %t.obj %s`.
- The file contains 4 FileCheck expectation line(s); representative checks include `CHECK:                         Old FPO Data`; `CHECK-NEXT: ============================================================`; `CHECK-NEXT:   RVA    | Code | Locals | Params | Prolog | Saved Regs | Use BP | Has SEH | F`.
- The test declares lit requirements: `# REQUIRES: x86`.
