# Research: sources/llvm-project/lld/test/COFF/lto-emit-asm.ll

## Purpose
Exercises COFF LTO and ThinLTO integration in lld-link, covering code generation, archive extraction, cache handling, debug output, machine selection, pass options, and symbol resolution.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-o`, `/lldemit:asm`, `/dll`, `/noentry`, `/include:f1`, `/include:f2`, `/opt:lldltopartitions=1`, `/out:`, `/lldsavetemps`, `-check-prefix=OPT`.
- Named symbols under test include `f1`, `f2`.
- COFF/PE sections or records referenced include `.obj`, `.lto`, `.s`, `.opt`, `.bc`.
- The source uses LLVM IR definitions, globals, comdats, attributes, or module flags as the input API for LTO-oriented lld behavior.

## Control Flow
- The lit flow starts from LLVM IR or bitcode, using `llvm-as`, `opt`, or `llc` to produce LTO or native COFF inputs.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- Observed FileCheck prefixes include `CHECK-DAG`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `FileCheck`, `llvm-as`, `opt`, `cat`.

## Integration Points
- Integrates the COFF driver with LLVM bitcode loading, LTO code generation, ThinLTO cache/output plumbing, and post-LTO symbol resolution.

## Risks
- LTO tests are sensitive to pass-pipeline changes, late materialization, cache permissions, and symbols that appear only after code generation.

## Test and Build Signals
- The file contains 6 RUN directive(s); the first directive is `llvm-as %s -o %t.obj`.
- The file contains 4 FileCheck expectation line(s); representative checks include `CHECK-DAG: # -- Begin function f1`; `CHECK-DAG: f1:`; `CHECK-DAG: # -- Begin function f2`.
- The test declares lit requirements: `; REQUIRES: x86`.
