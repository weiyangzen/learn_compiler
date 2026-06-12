# Research: sources/llvm-project/lld/test/COFF/export-weak-alias.s

## Purpose
Exercises COFF DLL export handling in lld-link, including export table contents, import-library symbols, decorated names, ordinals, architecture-specific export records, and failure limits.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-triple`, `-o`, `-filetype=obj`, `-out:`, `-dll`, `-nodefaultlib`, `-noentry`.
- Named symbols under test include `@feat.00`, `foo_def`.
- COFF/PE sections or records referenced include `.obj`, `.dll`, `.lib`, `.s`, `.tmp`, `.set`, `.file`, `.c`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.
- The relevant PE structures are the export directory and the import library records emitted for exported symbols.

## Control Flow
- The lit flow starts by assembling this source into one or more COFF objects with `llvm-mc`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `FileCheck`, `llvm-nm`.
- Target triples include `x86_64-windows-msvc`.

## Integration Points
- Integrates with lld COFF export parsing, export table layout, import-library writer behavior, and symbol decoration logic.

## Risks
- Export-name decoration is easy to regress because x86 stdcall/fastcall, C++ mangled names, weak aliases, and data exports use different public-name rules.

## Test and Build Signals
- The file contains 3 RUN directive(s); the first directive is `llvm-mc -triple x86_64-windows-msvc %s -o %t.obj -filetype=obj`.
- The file contains 3 FileCheck expectation line(s); representative checks include `CHECK: export-weak-alias.s.tmp.dll:`; `CHECK: 00000000 T __imp_foo_dll{{$}}`; `CHECK: 00000000 T foo_dll{{$}}`.
- The test declares lit requirements: `# REQUIRES: x86`.
