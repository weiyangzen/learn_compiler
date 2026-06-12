# Research: sources/llvm-project/lld/test/COFF/include-lto.ll

## Purpose
Tests `/include` and `/includeoptional` behavior with archive extraction, LTO symbols, export auto-selection, and undefined optional references.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-o`, `/dll`, `/out:`, `-d`.
- Named symbols under test include `_DllMainCRTStartup`, `foo`.
- COFF/PE sections or records referenced include `.obj`, `.dll`, `.linker`, `.options`.
- The source uses LLVM IR definitions, globals, comdats, attributes, or module flags as the input API for LTO-oriented lld behavior.

## Control Flow
- The lit flow starts from LLVM IR or bitcode, using `llvm-as`, `opt`, or `llc` to produce LTO or native COFF inputs.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-objdump`, `FileCheck`, `llvm-as`, `opt`.

## Integration Points
- Integrates the COFF driver with LLVM bitcode loading, LTO code generation, ThinLTO cache/output plumbing, and post-LTO symbol resolution.

## Risks
- LTO tests are sensitive to pass-pipeline changes, late materialization, cache permissions, and symbols that appear only after code generation.

## Test and Build Signals
- The file contains 3 RUN directive(s); the first directive is `llvm-as -o %t.obj %s`.
- The file contains 2 FileCheck expectation line(s); representative checks include `CHECK: xorl %eax, %eax`; `CHECK-NEXT: retq`.
- The test declares lit requirements: `; REQUIRES: x86`.
