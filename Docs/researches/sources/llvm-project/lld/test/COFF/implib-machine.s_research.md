# Research: sources/llvm-project/lld/test/COFF/implib-machine.s

## Purpose
Checks that import libraries created for different COFF machine types are accepted or rejected consistently by lld-link.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-machine:i386`, `-out:`, `-def:`, `-machine:amd64`, `-triple`, `-filetype=obj`, `-o`, `-dll`, `-noentry`, `-check-prefix=ERR32`.
- Named symbols under test include `@feat.00`, `feat.00`.
- COFF/PE sections or records referenced include `.dir`, `.lib`, `.s`, `.obj`, `.dll`, `.rva`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.

## Control Flow
- The lit flow first splits the combined test into temporary input files, so later commands can model multiple objects, DEF files, or archives from one source.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- At least one path intentionally expects link failure, so the diagnostic text is part of the asserted behavior.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `FileCheck`, `llvm-lib`, `split-file`, `not`.
- Target triples include `i686-windows-msvc`, `x86_64-windows-msvc`.
- Explicit COFF machine selections include `i386`, `amd64`.

## Integration Points
- Integrates with the COFF lld regression suite through lit substitutions, temporary artifacts, and FileCheck-based output validation.

## Risks
- Negative diagnostics must remain precise enough for FileCheck while avoiding wording churn that obscures the underlying validation contract.

## Test and Build Signals
- The file contains 7 RUN directive(s); the first directive is `split-file %s %t.dir`.
- There are no FileCheck lines in the file; success is determined by lit configuration side effects or command exit status in dependent tests.
- The test declares lit requirements: `# REQUIRES: x86`.
