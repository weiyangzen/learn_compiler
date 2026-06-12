# Research: sources/llvm-project/lld/test/COFF/lto-cache-errors.ll

## Purpose
Exercises COFF LTO and ThinLTO integration in lld-link, covering code generation, archive extraction, cache handling, debug output, machine selection, pass options, and symbol resolution.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-module-hash`, `-module-summary`, `-o`, `-Rf`, `-crash`, `/lldltocache:`, `/out:`, `/entry:main`.
- Named symbols under test include `globalfunc`.
- COFF/PE sections or records referenced include `.o`, `.ll`, `.cache`.
- The source uses LLVM IR definitions, globals, comdats, attributes, or module flags as the input API for LTO-oriented lld behavior.

## Control Flow
- The lit flow starts from LLVM IR or bitcode, using `llvm-as`, `opt`, or `llc` to produce LTO or native COFF inputs.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- At least one path intentionally expects link failure, so the diagnostic text is part of the asserted behavior.
- Observed FileCheck prefixes include `CHECK`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `FileCheck`, `opt`, `not`, `mkdir`, `rm`.
- External test inputs referenced from this file include `%p/Inputs/lto-cache.ll`.

## Integration Points
- Integrates the COFF driver with LLVM bitcode loading, LTO code generation, ThinLTO cache/output plumbing, and post-LTO symbol resolution.

## Risks
- LTO tests are sensitive to pass-pipeline changes, late materialization, cache permissions, and symbols that appear only after code generation.

## Test and Build Signals
- The file contains 5 RUN directive(s); the first directive is `opt -module-hash -module-summary %s -o %t.o`.
- The file contains 1 FileCheck expectation line(s); representative checks include `CHECK: LLVM ERROR: can't create cache directory {{.*}}/nonexistant/: Permission denied`.
- The test declares lit requirements: `; REQUIRES: x86, non-root-user`.
