# Research: sources/llvm-project/lld/test/COFF/export-deleting-dtor.s

## Purpose
Exercises COFF DLL export handling in lld-link, including export table contents, import-library symbols, decorated names, ordinals, architecture-specific export records, and failure limits.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-triple=x86_64-windows-msvc`, `-defsym`, `-filetype=obj`, `-o`, `-entry:dllmain`, `-dll`, `-export:`, `-out:`, `-def:`.
- Named symbols under test include `dllmain`, `??_GFoo@@UEAAPEAXI@Z`.
- COFF/PE sections or records referenced include `.obj`, `.dll`, `.if`, `.endif`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.
- The relevant PE structures are the export directory and the import library records emitted for exported symbols.

## Control Flow
- The lit flow starts by assembling this source into one or more COFF objects with `llvm-mc`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- Observed FileCheck prefixes include `CHECK`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `FileCheck`.
- Target triples include `x86_64-windows-msvc`.

## Integration Points
- Integrates with lld COFF export parsing, export table layout, import-library writer behavior, and symbol decoration logic.

## Risks
- Export-name decoration is easy to regress because x86 stdcall/fastcall, C++ mangled names, weak aliases, and data exports use different public-name rules.

## Test and Build Signals
- The file contains 6 RUN directive(s); the first directive is `llvm-mc -triple=x86_64-windows-msvc -defsym drectve=0 %s -filetype=obj -o %t.obj`.
- The file contains 1 FileCheck expectation line(s); representative checks include `CHECK: export of deleting dtor:{{.*}}Foo{{.*}}`.
- The test declares lit requirements: `# REQUIRES: x86`.
