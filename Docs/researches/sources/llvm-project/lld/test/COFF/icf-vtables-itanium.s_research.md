# Research: sources/llvm-project/lld/test/COFF/icf-vtables-itanium.s

## Purpose
Tests identical code folding decisions and their interaction with associative sections, unwind metadata, vtables, exports, executable output, and safe ICF constraints.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-triple=x86_64-windows-gnu`, `-filetype=obj`, `-o`, `/out:`, `/entry:main`, `/subsystem:console`, `-s`.
- Named symbols under test include `main`, `_ZTS`, `_ZTV`, `_ZTVa`.
- COFF/PE sections or records referenced include `.obj`, `.exe`, `.rdata`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.

## Control Flow
- The lit flow starts by assembling this source into one or more COFF objects with `llvm-mc`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `llvm-objdump`, `FileCheck`.
- Target triples include `x86_64-windows-gnu`.

## Integration Points
- Integrates with mark-live garbage collection, associative COMDAT handling, and identical code folding decisions.

## Risks
- ICF can over-fold if associative metadata, unwind records, exported symbols, or vtable identity constraints are not included in equivalence decisions.

## Test and Build Signals
- The file contains 3 RUN directive(s); the first directive is `llvm-mc -triple=x86_64-windows-gnu -filetype=obj -o %t.obj %s`.
- The file contains 3 FileCheck expectation line(s); representative checks include `CHECK: Contents of section .text:`; `CHECK-NEXT: 140001000 00200040 01000000 01200040 01000000`; `CHECK-NEXT: 140001010 01200040 01000000`.
- The test declares lit requirements: `# REQUIRES: x86`.
