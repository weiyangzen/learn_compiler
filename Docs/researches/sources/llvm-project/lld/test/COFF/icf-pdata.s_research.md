# Research: sources/llvm-project/lld/test/COFF/icf-pdata.s

## Purpose
Tests identical code folding decisions and their interaction with associative sections, unwind metadata, vtables, exports, executable output, and safe ICF constraints.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-triple`, `-filetype=obj`, `-o`, `-dll`, `-noentry`, `-out:`, `-merge:.xdata=.xdata`, `-sections`, `-coff-exports`.
- Named symbols under test include `xdata1`, `xdata1a`, `xdata1b`.
- COFF/PE sections or records referenced include `.obj`, `.dll`, `.pdata`, `.xdata`, `xdata1`, `xdata1a`, `xdata1b`, `.p2align`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.
- The relevant PE structures are the export directory and the import library records emitted for exported symbols.
- The test is sensitive to lld section graph equivalence classes used by identical code folding and associative section retention.

## Control Flow
- The lit flow starts by assembling this source into one or more COFF objects with `llvm-mc`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `llvm-readobj`, `FileCheck`, `not`.
- Target triples include `x86_64-windows-msvc`.

## Integration Points
- Integrates with lld COFF export parsing, export table layout, import-library writer behavior, and symbol decoration logic.
- Integrates with mark-live garbage collection, associative COMDAT handling, and identical code folding decisions.
- Integrates with CodeView/PDB generation, debug section retention, and debug symbol filtering after GC or import resolution.
- Integrates with Windows unwind metadata sorting, validation, and `.pdata`/`.xdata` association rules.

## Risks
- ICF can over-fold if associative metadata, unwind records, exported symbols, or vtable identity constraints are not included in equivalence decisions.

## Test and Build Signals
- The file contains 3 RUN directive(s); the first directive is `llvm-mc %s -triple x86_64-windows-msvc -filetype=obj -o %t.obj`.
- The file contains 10 FileCheck expectation line(s); representative checks include `CHECK:         Name: .pdata`; `CHECK-NEXT:    VirtualSize: 0x18`; `CHECK:         Name: .xdata`.
- The test declares lit requirements: `# REQUIRES: x86`.
