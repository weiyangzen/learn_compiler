# Research: sources/llvm-project/lld/test/COFF/invalid-entry.s

## Purpose
Exercises the diagnostic for an empty `/entry:` argument from the command line and from `.drectve` input.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-filetype=obj`, `-triple=x86_64-windows`, `-o`, `-out:out.dll`, `-dll`, `-entry:`.
- Named symbols under test include `func`.
- COFF/PE sections or records referenced include `.dir`, `.s`, `.obj`, `.dll`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.

## Control Flow
- The lit flow first splits the combined test into temporary input files, so later commands can model multiple objects, DEF files, or archives from one source.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- At least one path intentionally expects link failure, so the diagnostic text is part of the asserted behavior.
- Observed FileCheck prefixes include `CHECK`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `FileCheck`, `split-file`, `env`, `not`.
- Target triples include `x86_64-windows`.
- The test depends on the `LLD_IN_TEST` environment convention to expose deterministic test diagnostics or fatal-error behavior.

## Integration Points
- Integrates with the COFF lld regression suite through lit substitutions, temporary artifacts, and FileCheck-based output validation.

## Risks
- Negative diagnostics must remain precise enough for FileCheck while avoiding wording churn that obscures the underlying validation contract.

## Test and Build Signals
- The file contains 5 RUN directive(s); the first directive is `split-file %s %t.dir && cd %t.dir`.
- The file contains 1 FileCheck expectation line(s); representative checks include `CHECK: error: missing entry point symbol name`.
- The test declares lit requirements: `# REQUIRES: x86`.
