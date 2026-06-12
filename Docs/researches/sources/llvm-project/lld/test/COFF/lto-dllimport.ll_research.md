# Research: sources/llvm-project/lld/test/COFF/lto-dllimport.ll

## Purpose
Exercises COFF LTO and ThinLTO integration in lld-link, covering code generation, archive extraction, cache handling, debug output, machine selection, pass options, and symbol resolution.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-o`, `-filetype=obj`, `-entry:main`, `-out:`.
- Named symbols under test include `main`, `variable`, `foo`.
- COFF/PE sections or records referenced include `.dir`, `.ll`, `.main`, `.bc`, `.other`, `.obj`, `.exe`, `.module`.
- The source uses LLVM IR definitions, globals, comdats, attributes, or module flags as the input API for LTO-oriented lld behavior.

## Control Flow
- The lit flow first splits the combined test into temporary input files, so later commands can model multiple objects, DEF files, or archives from one source.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-as`, `llc`, `split-file`.

## Integration Points
- Integrates with import-library reading/writing and PE import directory construction.
- Integrates the COFF driver with LLVM bitcode loading, LTO code generation, ThinLTO cache/output plumbing, and post-LTO symbol resolution.

## Risks
- LTO tests are sensitive to pass-pipeline changes, late materialization, cache permissions, and symbols that appear only after code generation.

## Test and Build Signals
- The file contains 9 RUN directive(s); the first directive is `split-file %s %t.dir`.
- There are no FileCheck lines in the file; success is determined by lit configuration side effects or command exit status in dependent tests.
- The test declares lit requirements: `; REQUIRES: x86`.
