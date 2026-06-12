# Research: sources/llvm-project/lld/test/COFF/invalid-input-pdb.ll

## Purpose
Ensures an invalid but unused PDB input file does not fail a successful link, even with warnings treated as errors.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-o`, `/out:`, `/entry:main`, `/subsystem:console`, `/WX`.
- Named symbols under test include `main`.
- COFF/PE sections or records referenced include `.obj`, `.exe`, `.pdb`.
- The source uses LLVM IR definitions, globals, comdats, attributes, or module flags as the input API for LTO-oriented lld behavior.
- The debug data structures are CodeView/PDB streams such as publics, globals, frame data, inlinee lines, and symbol records.

## Control Flow
- The lit flow starts from LLVM IR or bitcode, using `llvm-as`, `opt`, or `llc` to produce LTO or native COFF inputs.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-as`, `sed`.
- External test inputs referenced from this file include `%S/Inputs/bad-block-size.pdb`.

## Integration Points
- Integrates the COFF driver with LLVM bitcode loading, LTO code generation, ThinLTO cache/output plumbing, and post-LTO symbol resolution.
- Integrates with CodeView/PDB generation, debug section retention, and debug symbol filtering after GC or import resolution.

## Risks
- PDB expectations can drift when CodeView record layout, section indices, GC filtering, or debug path handling changes.

## Test and Build Signals
- The file contains 2 RUN directive(s); the first directive is `llvm-as -o %t.obj %s`.
- There are no FileCheck lines in the file; success is determined by lit configuration side effects or command exit status in dependent tests.
- The test declares lit requirements: `; REQUIRES: x86`.
