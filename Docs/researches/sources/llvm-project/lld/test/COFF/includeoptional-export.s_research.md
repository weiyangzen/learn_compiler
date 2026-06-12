# Research: sources/llvm-project/lld/test/COFF/includeoptional-export.s

## Purpose
Tests `/include` and `/includeoptional` behavior with archive extraction, LTO symbols, export auto-selection, and undefined optional references.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-filetype=obj`, `-triple=x86_64-win32-gnu`, `-o`, `-f`, `-dll`, `-out:`, `-entry:entry`, `-includeoptional:libfunc`, `-coff-exports`, `-implicit-check-not=Name:`.
- Named symbols under test include `entry`, `myfunc`, `libfunc`, `otherlibfunc`.
- COFF/PE sections or records referenced include `.dir`, `.s`, `.main`, `.o`, `.lib1`, `.lib2`, `.lib`, `.a`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.
- The relevant PE structures are the export directory and the import library records emitted for exported symbols.

## Control Flow
- The lit flow first splits the combined test into temporary input files, so later commands can model multiple objects, DEF files, or archives from one source.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK-DEFAULT`, `CHECK-INCLUDEOPTIONAL`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `llvm-readobj`, `FileCheck`, `opt`, `split-file`, `not`, `rm`.
- Target triples include `x86_64-win32-gnu`.

## Integration Points
- Integrates with lld COFF export parsing, export table layout, import-library writer behavior, and symbol decoration logic.

## Risks
- Export-name decoration is easy to regress because x86 stdcall/fastcall, C++ mangled names, weak aliases, and data exports use different public-name rules.

## Test and Build Signals
- The file contains 10 RUN directive(s); the first directive is `split-file %s %t.dir`.
- The file contains 4 FileCheck expectation line(s); representative checks include `CHECK-DEFAULT: Name: myfunc`; `CHECK-INCLUDEOPTIONAL: Name: libfunc`; `CHECK-INCLUDEOPTIONAL: Name: myfunc`.
- The test declares lit requirements: `// REQUIRES: x86`.
