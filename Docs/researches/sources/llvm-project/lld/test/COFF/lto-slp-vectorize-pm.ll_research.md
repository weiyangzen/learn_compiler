# Research: sources/llvm-project/lld/test/COFF/lto-slp-vectorize-pm.ll

## Purpose
Exercises COFF LTO and ThinLTO integration in lld-link, covering code generation, archive extraction, cache handling, debug output, machine selection, pass options, and symbol resolution.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-module-summary`, `-o`, `-opt:lldlto=0`, `-dll`, `-noentry`, `-opt:ltodebugpassmanager`, `-lldsavetemps`, `-out:`, `-check-prefix=CHECK-O0-SLP`, `-check-prefix=CHECK-O0-LPV`.
- Named symbols under test include `foo`.
- COFF/PE sections or records referenced include `.obj`, `.dll`, `.opt`, `.bc`, `.loop`, `.isvectorized`, `.body`, `.iv`.
- The source uses LLVM IR definitions, globals, comdats, attributes, or module flags as the input API for LTO-oriented lld behavior.

## Control Flow
- The lit flow starts from LLVM IR or bitcode, using `llvm-as`, `opt`, or `llc` to produce LTO or native COFF inputs.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- Observed FileCheck prefixes include `CHECK-O0-SLP-NOT`, `CHECK-O1-SLP-NOT`, `CHECK-O2-SLP`, `CHECK-O3-SLP`, `CHECK-O0-LPV-NOT`, `CHECK-O1-LPV-NOT`, `CHECK-O2-LPV`, `CHECK-O3-LPV`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `FileCheck`, `opt`.

## Integration Points
- Integrates the COFF driver with LLVM bitcode loading, LTO code generation, ThinLTO cache/output plumbing, and post-LTO symbol resolution.
- Integrates with CodeView/PDB generation, debug section retention, and debug symbol filtering after GC or import resolution.

## Risks
- LTO tests are sensitive to pass-pipeline changes, late materialization, cache permissions, and symbols that appear only after code generation.

## Test and Build Signals
- The file contains 9 RUN directive(s); the first directive is `opt -module-summary %s -o %t.obj`.
- The file contains 8 FileCheck expectation line(s); representative checks include `CHECK-O0-SLP-NOT: Running pass: SLPVectorizerPass`; `CHECK-O1-SLP-NOT: Running pass: SLPVectorizerPass`; `CHECK-O2-SLP: Running pass: SLPVectorizerPass`.
- The test declares lit requirements: `; REQUIRES: x86`.
