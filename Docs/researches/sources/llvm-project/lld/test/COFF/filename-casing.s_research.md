# Research: sources/llvm-project/lld/test/COFF/filename-casing.s

## Purpose
Checks that diagnostics preserve object-file and library-member filename casing when reporting unresolved or related symbol errors.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-p`, `-filetype=obj`, `-triple=x86_64-windows-msvc`, `-o`, `/entry:main`, `-check-prefix=OBJECT`, `/out:`, `/machine:x64`, `-check-prefix=ARCHIVE`.
- Named symbols under test include `main`.
- COFF/PE sections or records referenced include `.dir`, `.obj`, `.lib`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.

## Control Flow
- The lit flow begins with setup commands declared in the RUN lines, then feeds the generated artifacts to lld-link or LLVM inspection tools.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- At least one path intentionally expects link failure, so the diagnostic text is part of the asserted behavior.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `FileCheck`, `llvm-lib`, `not`, `mkdir`.
- Target triples include `x86_64-windows-msvc`.
- Explicit COFF machine selections include `x64`.

## Integration Points
- Integrates with the COFF lld regression suite through lit substitutions, temporary artifacts, and FileCheck-based output validation.

## Risks
- Negative diagnostics must remain precise enough for FileCheck while avoiding wording churn that obscures the underlying validation contract.

## Test and Build Signals
- The file contains 5 RUN directive(s); the first directive is `mkdir -p %t.dir`.
- There are no FileCheck lines in the file; success is determined by lit configuration side effects or command exit status in dependent tests.
- The test declares lit requirements: `# REQUIRES: x86`.
