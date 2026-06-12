# Research: sources/llvm-project/lld/test/COFF/imports-ordinal-only.s

## Purpose
Exercises import library consumption and GNU import-library conventions, including auto-export behavior, ordinal-only imports, and import-table inspection.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-machine:x86`, `-def:`, `-implib:`, `-triple=i386-pc-win32`, `-filetype=obj`, `-o`, `-out:`, `-entry:main`, `-subsystem:console`, `-safeseh:no`.
- Named symbols under test include `_main`.
- COFF/PE sections or records referenced include `.a`, `.obj`, `.exe`, `test.dll`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.

## Control Flow
- The lit flow begins with setup commands declared in the RUN lines, then feeds the generated artifacts to lld-link or LLVM inspection tools.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `llvm-objdump`, `FileCheck`.
- Target triples include `i386-pc-win32`.
- Explicit COFF machine selections include `x86`.
- External test inputs referenced from this file include `%p/Inputs/ordinal-only-implib.def`.

## Integration Points
- Integrates with import-library reading/writing and PE import directory construction.
- Integrates with CodeView/PDB generation, debug section retention, and debug symbol filtering after GC or import resolution.

## Risks
- The main risk is accidental drift between the focused lit scenario and the COFF driver behavior it is intended to lock down.

## Test and Build Signals
- The file contains 4 RUN directive(s); the first directive is `lld-link -machine:x86 -def:%p/Inputs/ordinal-only-implib.def -implib:%t-implib.a`.
- The file contains 5 FileCheck expectation line(s); representative checks include `CHECK: The Import Tables:`; `CHECK:     DLL Name: test.dll`; `CHECK-NEXT:     Hint/Ord  Name`.
- The test declares lit requirements: `# REQUIRES: x86`.
