# Research: sources/llvm-project/lld/test/COFF/gfids-icf.s

## Purpose
Validates Guard CF function ID table construction from `.gfids` metadata, including relocation interpretation, corrupt entries, garbage collection, ICF, and fallback behavior.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-triple`, `-filetype=obj`, `-o`, `-guard:cf`, `-out:`, `-opt:icf`, `-entry:main`, `-file-headers`, `-coff-load-config`, `-check-prefix=CHECK`.
- Named symbols under test include `@feat.00`, `feat.00`, `icf1`, `icf2`, `fp1`, `fp2`, `main`, `_load_config_used`.
- COFF/PE sections or records referenced include `.obj`, `.exe`, `.gfids`, `.gfids$y`, `.symidx`, `.rdata`, `.fill`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.
- The relevant PE data structure is the load-config directory, including CFG tables such as GuardFidTable, GuardIatTable, longjmp, or EH continuation arrays.
- The test is sensitive to lld section graph equivalence classes used by identical code folding and associative section retention.

## Control Flow
- The lit flow starts by assembling this source into one or more COFF objects with `llvm-mc`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `llvm-readobj`, `FileCheck`, `opt`, `sed`, `cat`.
- Target triples include `x86_64-windows-msvc`.

## Integration Points
- Integrates with PE load-config emission and Control Flow Guard metadata collection from object sections and LTO outputs.
- Integrates with mark-live garbage collection, associative COMDAT handling, and identical code folding decisions.

## Risks
- CFG table entries are address-sensitive; GC, ICF, thunk insertion, relocation width, and table alignment can silently produce invalid load-config metadata.
- ICF can over-fold if associative metadata, unwind records, exported symbols, or vtable identity constraints are not included in equivalence decisions.

## Test and Build Signals
- The file contains 6 RUN directive(s); the first directive is `llvm-mc -triple x86_64-windows-msvc %s -filetype=obj -o %t.obj`.
- The file contains 21 FileCheck expectation line(s); representative checks include `CHECK: ImageBase: 0x140000000`; `CHECK: LoadConfig [`; `CHECK:   SEHandlerTable: 0x0`.
- The test declares lit requirements: `# REQUIRES: x86`.
