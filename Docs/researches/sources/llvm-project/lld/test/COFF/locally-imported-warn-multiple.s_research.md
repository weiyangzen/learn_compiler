# Research: sources/llvm-project/lld/test/COFF/locally-imported-warn-multiple.s

## Purpose
Checks warnings for symbols that are both locally defined and imported, including ARM64X paired objects and multiple importers.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-p`, `-filetype=obj`, `-triple=x86_64-windows-msvc`, `-o`, `/entry:main`.
- Named symbols under test include `main`.
- COFF/PE sections or records referenced include `.dir`, `.obj`, `.s`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.

## Control Flow
- The lit flow begins with setup commands declared in the RUN lines, then feeds the generated artifacts to lld-link or LLVM inspection tools.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `FileCheck`, `mkdir`.
- Target triples include `x86_64-windows-msvc`.
- External test inputs referenced from this file include `%S/Inputs/locally-imported-def.s`, `%S/Inputs/locally-imported-imp.s`.

## Integration Points
- Integrates with import-library reading/writing and PE import directory construction.

## Risks
- The main risk is accidental drift between the focused lit scenario and the COFF driver behavior it is intended to lock down.

## Test and Build Signals
- The file contains 6 RUN directive(s); the first directive is `mkdir -p %t.dir`.
- The file contains 2 FileCheck expectation line(s); representative checks include `CHECK: warning: [[TESTDIR:.+]]locally-imported-imp1.obj: locally defined symbol imported: `; `CHECK-NEXT: warning: [[TESTDIR:.+]]locally-imported-imp2.obj: locally defined symbol impor`.
- The test declares lit requirements: `# REQUIRES: x86`.
