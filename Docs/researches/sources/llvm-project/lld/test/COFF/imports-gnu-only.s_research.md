# Research: sources/llvm-project/lld/test/COFF/imports-gnu-only.s

## Purpose
Exercises import library consumption and GNU import-library conventions, including auto-export behavior, ordinal-only imports, and import-table inspection.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-triple=x86_64-windows-gnu`, `-filetype=obj`, `-o`, `-f`, `-out:`, `-entry:main`, `-subsystem:console`, `-s`, `-check-prefix=DATA`.
- Named symbols under test include `main`.
- COFF/PE sections or records referenced include `.s`, `.o`, `.a`, `.obj`, `.exe`, `.rdata`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.

## Control Flow
- The lit flow starts by assembling this source into one or more COFF objects with `llvm-mc`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `rm`.
- Target triples include `x86_64-windows-gnu`.
- External test inputs referenced from this file include `%p/Inputs/gnu-implib-head.s`, `%p/Inputs/gnu-implib-func.s`, `%p/Inputs/gnu-implib-tail.s`.

## Integration Points
- Integrates with import-library reading/writing and PE import directory construction.

## Risks
- The main risk is accidental drift between the focused lit scenario and the COFF driver behavior it is intended to lock down.

## Test and Build Signals
- The file contains 9 RUN directive(s); the first directive is `llvm-mc -triple=x86_64-windows-gnu %p/Inputs/gnu-implib-head.s -filetype=obj -o %t-dabcdh.o`.
- There are no FileCheck lines in the file; success is determined by lit configuration side effects or command exit status in dependent tests.
- The test declares lit requirements: `# REQUIRES: x86`.
