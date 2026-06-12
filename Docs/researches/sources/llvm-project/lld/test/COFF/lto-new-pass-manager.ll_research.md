# Research: sources/llvm-project/lld/test/COFF/lto-new-pass-manager.ll

## Purpose
Exercises COFF LTO and ThinLTO integration in lld-link, covering code generation, archive extraction, cache handling, debug output, machine selection, pass options, and symbol resolution.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-o`, `-entry:main`, `-opt:ltodebugpassmanager`, `-check-prefix=ENABLED`.
- Named symbols under test include `main`.
- COFF/PE sections or records referenced include `.obj`.
- The source uses LLVM IR definitions, globals, comdats, attributes, or module flags as the input API for LTO-oriented lld behavior.

## Control Flow
- The lit flow starts from LLVM IR or bitcode, using `llvm-as`, `opt`, or `llc` to produce LTO or native COFF inputs.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `FileCheck`, `llvm-as`, `opt`.

## Integration Points
- Integrates the COFF driver with LLVM bitcode loading, LTO code generation, ThinLTO cache/output plumbing, and post-LTO symbol resolution.
- Integrates with CodeView/PDB generation, debug section retention, and debug symbol filtering after GC or import resolution.

## Risks
- LTO tests are sensitive to pass-pipeline changes, late materialization, cache permissions, and symbols that appear only after code generation.

## Test and Build Signals
- The file contains 2 RUN directive(s); the first directive is `llvm-as %s -o %t.obj`.
- There are no FileCheck lines in the file; success is determined by lit configuration side effects or command exit status in dependent tests.
- The test declares lit requirements: `; REQUIRES: x86`.
