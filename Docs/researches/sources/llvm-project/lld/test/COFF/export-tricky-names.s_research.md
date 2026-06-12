# Research: sources/llvm-project/lld/test/COFF/export-tricky-names.s

## Purpose
Exercises COFF DLL export handling in lld-link, including export table contents, import-library symbols, decorated names, ordinals, architecture-specific export records, and failure limits.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-e`, `-filetype=obj`, `-triple=x86_64-windows-msvc`, `-defsym`, `-o`, `-entry:dllmain`, `-dll`, `-def:`, `-out:`, `-coff-exports`.
- Named symbols under test include `dllmain`, `foo.bar`.
- COFF/PE sections or records referenced include `.bar`, `.obj`, `.dll`, `foo.bar`, `.if`, `.endif`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.
- The relevant PE structures are the export directory and the import library records emitted for exported symbols.

## Control Flow
- The lit flow begins with setup commands declared in the RUN lines, then feeds the generated artifacts to lld-link or LLVM inspection tools.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `llvm-readobj`, `FileCheck`.
- Target triples include `x86_64-windows-msvc`.

## Integration Points
- Integrates with lld COFF export parsing, export table layout, import-library writer behavior, and symbol decoration logic.

## Risks
- Export-name decoration is easy to regress because x86 stdcall/fastcall, C++ mangled names, weak aliases, and data exports use different public-name rules.

## Test and Build Signals
- The file contains 9 RUN directive(s); the first directive is `echo -e "EXPORTS\n  foo.bar" > %t.def`.
- The file contains 1 FileCheck expectation line(s); representative checks include `CHECK: Name: foo.bar`.
- The test declares lit requirements: `# REQUIRES: x86`.
