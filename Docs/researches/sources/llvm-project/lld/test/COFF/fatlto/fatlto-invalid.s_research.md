# Research: sources/llvm-project/lld/test/COFF/fatlto/fatlto-invalid.s

## Purpose
Covers the error path for `/fat-lto-objects` when the input object advertises invalid embedded bitcode content.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-filetype=obj`, `-triple=i386-pc-win32`, `-o`, `/out:`, `/dev`, `/fat-lto-objects`.
- COFF/PE sections or records referenced include `.llvm`, `.lto`, `.embedded`, `.object`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.

## Control Flow
- The lit flow starts by assembling this source into one or more COFF objects with `llvm-mc`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- At least one path intentionally expects link failure, so the diagnostic text is part of the asserted behavior.
- Observed FileCheck prefixes include `CHECK`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `FileCheck`, `env`, `not`.
- Target triples include `i386-pc-win32`.
- The test depends on the `LLD_IN_TEST` environment convention to expose deterministic test diagnostics or fatal-error behavior.

## Integration Points
- Integrates the COFF driver with LLVM bitcode loading, LTO code generation, ThinLTO cache/output plumbing, and post-LTO symbol resolution.

## Risks
- LTO tests are sensitive to pass-pipeline changes, late materialization, cache permissions, and symbols that appear only after code generation.
- Negative diagnostics must remain precise enough for FileCheck while avoiding wording churn that obscures the underlying validation contract.

## Test and Build Signals
- The file contains 2 RUN directive(s); the first directive is `llvm-mc -filetype=obj -triple=i386-pc-win32 %s -o %t`.
- The file contains 1 FileCheck expectation line(s); representative checks include `CHECK: error:{{.*}} Invalid bitcode signature`.
- The test declares lit requirements: `# REQUIRES: x86`.
