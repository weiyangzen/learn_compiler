# Research: sources/llvm-project/lld/test/COFF/lto-cpu-string.ll

## Purpose
Exercises COFF LTO and ThinLTO integration in lld-link, covering code generation, archive extraction, cache handling, debug output, machine selection, pass options, and symbol resolution.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-o`, `-noentry`, `-nodefaultlib`, `-out:`, `-dll`, `-d`, `-section=`, `-no-leading-addr`, `-no-show-raw-insn`, `-mllvm:-mcpu=znver1`.
- Named symbols under test include `foo`.
- COFF/PE sections or records referenced include `.obj`, `.dll`, `.znver1`, `.p2align`.
- The source uses LLVM IR definitions, globals, comdats, attributes, or module flags as the input API for LTO-oriented lld behavior.

## Control Flow
- The lit flow starts from LLVM IR or bitcode, using `llvm-as`, `opt`, or `llc` to produce LTO or native COFF inputs.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-objdump`, `FileCheck`, `llvm-as`.

## Integration Points
- Integrates the COFF driver with LLVM bitcode loading, LTO code generation, ThinLTO cache/output plumbing, and post-LTO symbol resolution.

## Risks
- LTO tests are sensitive to pass-pipeline changes, late materialization, cache permissions, and symbols that appear only after code generation.

## Test and Build Signals
- The file contains 5 RUN directive(s); the first directive is `llvm-as %s -o %t.obj`.
- The file contains 1 FileCheck expectation line(s); representative checks include `CHECK: nop{{$}}`.
- The test declares lit requirements: `; REQUIRES: x86`.
