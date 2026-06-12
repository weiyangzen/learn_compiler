# Research: sources/llvm-project/lld/test/COFF/export-all.s

## Purpose
Exercises COFF DLL export handling in lld-link, including export table contents, import-library symbols, decorated names, ordinals, architecture-specific export records, and failure limits.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-triple=i686-windows-gnu`, `-filetype=obj`, `-o`, `-lldmingw`, `-dll`, `-out:`, `-implib:`, `-coff-exports`, `-check-prefix=CHECK-RVA`, `-check-prefix=IMPLIB`.
- Named symbols under test include `_foobar`, `_DllMainCRTStartup@12`, `_dataSym`, `_unexported`, `__imp__unexported`, `.refptr._foobar`, `_comdatFunc`, `foobar\n.global`.
- COFF/PE sections or records referenced include `.obj`, `.dll`, `.lib`, `dataSym`, `foobar`, `comdatFunc`, `.refptr`, `.text$_comdatFunc`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.
- The relevant PE structures are the export directory and the import library records emitted for exported symbols.

## Control Flow
- The lit flow starts by assembling this source into one or more COFF objects with `llvm-mc`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, `CHECK-SAME`, `CHECK-NEXT`, `CHECK-EMPTY`, `CHECK-RVA`, `CHECK-RVA-NEXT`, `CHECK2`, `CHECK2-DEF`, `CHECK-EXCLUDE`, `CHECK-EXCLUDE-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `yaml2obj`, `llvm-readobj`, `FileCheck`, `opt`, `not`, `grep`, `mkdir`, `rm`, `cat`.
- Target triples include `i686-windows-gnu`, `x86_64-windows-gnu`.
- External test inputs referenced from this file include `%p/Inputs/export.yaml`, `%p/Inputs/hello32.yaml`, `%p/Inputs/std32.lib`.

## Integration Points
- Integrates with lld COFF export parsing, export table layout, import-library writer behavior, and symbol decoration logic.
- Integrates with import-library reading/writing and PE import directory construction.

## Risks
- Export-name decoration is easy to regress because x86 stdcall/fastcall, C++ mangled names, weak aliases, and data exports use different public-name rules.

## Test and Build Signals
- The file contains 31 RUN directive(s); the first directive is `llvm-mc -triple=i686-windows-gnu %s -filetype=obj -o %t.obj`.
- The file contains 28 FileCheck expectation line(s); representative checks include `CHECK:      Name:`; `CHECK-SAME:       comdatFunc`; `CHECK-NEXT: Name: dataSym`.
- The test declares lit requirements: `# REQUIRES: x86`.
