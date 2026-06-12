# Research: sources/llvm-project/lld/test/COFF/gc-dwarf.s

## Purpose
Verifies that section garbage collection interacts correctly with DWARF debug and exception-handling metadata without retaining dead code unnecessarily.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-triple=x86_64-windows-msvc`, `-filetype=obj`, `-o`, `-lldmap:`, `-out:`, `-opt:ref`, `-entry:main`, `-verbose`, `-check-prefix=MAP`, `-input-file=`.
- Named symbols under test include `@feat.00`, `main`, `used`, `unused1`, `unused2`.
- COFF/PE sections or records referenced include `.obj`, `.map`, `.exe`, `.s`, `.tmp`, `.set`, `.debug_info`, `.eh_frame`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.

## Control Flow
- The lit flow starts by assembling this source into one or more COFF objects with `llvm-mc`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NEXT`, `CHECK-NOT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `FileCheck`, `opt`, `not`, `sed`.
- Target triples include `x86_64-windows-msvc`.

## Integration Points
- Integrates with mark-live garbage collection, associative COMDAT handling, and identical code folding decisions.
- Integrates with CodeView/PDB generation, debug section retention, and debug symbol filtering after GC or import resolution.

## Risks
- The main risk is accidental drift between the focused lit scenario and the COFF driver behavior it is intended to lock down.

## Test and Build Signals
- The file contains 3 RUN directive(s); the first directive is `llvm-mc -triple=x86_64-windows-msvc %s -filetype=obj -o %t.obj`.
- The file contains 3 FileCheck expectation line(s); representative checks include `CHECK:      Discarded unused1`; `CHECK-NEXT: Discarded unused2`; `CHECK-NOT: Discarded`.
- The test declares lit requirements: `# REQUIRES: x86`.
