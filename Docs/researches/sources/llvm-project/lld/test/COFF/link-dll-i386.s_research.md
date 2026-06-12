# Research: sources/llvm-project/lld/test/COFF/link-dll-i386.s

## Purpose
Exercises linking against a freshly produced DLL import library, including x86, x64, ARM64EC, stdcall/fastcall/vectorcall decorations, and generated import tables.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-filetype=obj`, `-triple=i386-windows-gnu`, `-o`, `-safeseh:no`, `-noentry`, `-dll`, `-def:`, `-out:`, `-implib:`, `-lldmingw`.
- Named symbols under test include `_func1`, `_func2`, `_func3`, `_variable`, `_mainCRTStartup`, `.refptr._variable`.
- COFF/PE sections or records referenced include `.dir`, `.s`, `.lib`, `.o`, `.dll`, `.implib`, `.main`, `.exe`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.

## Control Flow
- The lit flow first splits the combined test into temporary input files, so later commands can model multiple objects, DEF files, or archives from one source.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `llvm-readobj`, `FileCheck`, `opt`, `split-file`, `not`.
- Target triples include `i386-windows-gnu`.

## Integration Points
- Integrates with import-library reading/writing and PE import directory construction.

## Risks
- The main risk is accidental drift between the focused lit scenario and the COFF driver behavior it is intended to lock down.

## Test and Build Signals
- The file contains 6 RUN directive(s); the first directive is `split-file %s %t.dir`.
- The file contains 7 FileCheck expectation line(s); representative checks include `CHECK:      Import {`; `CHECK-NEXT:   Name: link-dll-i386.s.tmp.lib.dll`; `CHECK-NEXT:   ImportLookupTableRVA:`.
- The test declares lit requirements: `# REQUIRES: x86`.
