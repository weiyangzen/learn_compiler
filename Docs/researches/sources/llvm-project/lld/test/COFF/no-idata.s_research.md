# Research: sources/llvm-project/lld/test/COFF/no-idata.s

## Purpose
Ensures an executable with no imports omits unnecessary `.idata` content and keeps import directories empty.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-triple=x86_64-windows-gnu`, `-filetype=obj`, `-o`, `-out:`, `-entry:main`, `-subsystem:console`, `-s`, `-check-prefix=DUMP`, `-file-headers`, `-check-prefix=DIRECTORY`.
- Named symbols under test include `main`.
- COFF/PE sections or records referenced include `.obj`, `.exe`, `.idata`, `.rdata`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.

## Control Flow
- The lit flow starts by assembling this source into one or more COFF objects with `llvm-mc`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `llvm-readobj`, `llvm-objdump`, `FileCheck`, `rm`.
- Target triples include `x86_64-windows-gnu`.

## Integration Points
- Integrates with import-library reading/writing and PE import directory construction.

## Risks
- The main risk is accidental drift between the focused lit scenario and the COFF driver behavior it is intended to lock down.

## Test and Build Signals
- The file contains 4 RUN directive(s); the first directive is `llvm-mc -triple=x86_64-windows-gnu %s -filetype=obj -o %t.obj`.
- There are no FileCheck lines in the file; success is determined by lit configuration side effects or command exit status in dependent tests.
- The test declares lit requirements: `# REQUIRES: x86`.
