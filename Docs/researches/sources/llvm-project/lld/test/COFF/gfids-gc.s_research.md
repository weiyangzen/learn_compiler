# Research: sources/llvm-project/lld/test/COFF/gfids-gc.s

## Purpose
Validates Guard CF function ID table construction from `.gfids` metadata, including relocation interpretation, corrupt entries, garbage collection, ICF, and fallback behavior.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-triple`, `-filetype=obj`, `-o`, `-guard:cf`, `-out:`, `-opt:noref`, `-entry:main`, `-file-headers`, `-coff-load-config`, `-check-prefix=CHECK-NOGC`.
- Named symbols under test include `@feat.00`, `feat.00`, `main`, `fp1`, `fp2`, `_load_config_used`.
- COFF/PE sections or records referenced include `.obj`, `.exe`, `.gfids$y`, `.gfids`, `.symidx`, `.rdata`, `.fill`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.
- The relevant PE data structure is the load-config directory, including CFG tables such as GuardFidTable, GuardIatTable, longjmp, or EH continuation arrays.

## Control Flow
- The lit flow starts by assembling this source into one or more COFF objects with `llvm-mc`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK-NOGC`, `CHECK-NOGC-NEXT`, `CHECK-GC`, `CHECK-GC-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `llvm-readobj`, `FileCheck`, `opt`, `not`, `sed`, `cat`.
- Target triples include `x86_64-windows-msvc`.

## Integration Points
- Integrates with PE load-config emission and Control Flow Guard metadata collection from object sections and LTO outputs.
- Integrates with mark-live garbage collection, associative COMDAT handling, and identical code folding decisions.
- Integrates with CodeView/PDB generation, debug section retention, and debug symbol filtering after GC or import resolution.

## Risks
- CFG table entries are address-sensitive; GC, ICF, thunk insertion, relocation width, and table alignment can silently produce invalid load-config metadata.

## Test and Build Signals
- The file contains 7 RUN directive(s); the first directive is `llvm-mc -triple x86_64-windows-msvc %s -filetype=obj -o %t.obj`.
- The file contains 43 FileCheck expectation line(s); representative checks include `CHECK-NOGC: ImageBase: 0x140000000`; `CHECK-NOGC: LoadConfig [`; `CHECK-NOGC:   SEHandlerTable: 0x0`.
- The test declares lit requirements: `# REQUIRES: x86`.
