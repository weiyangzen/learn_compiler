# Research: sources/llvm-project/lld/test/COFF/lto-obj-path.ll

## Purpose
Exercises COFF LTO and ThinLTO integration in lld-link, covering code generation, archive extraction, cache handling, debug output, machine selection, pass options, and symbol resolution.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-rf`, `-p`, `-module-summary`, `-o`, `-f`, `-thinlto-index-only`, `-lto-obj-path:`, `-out:`, `-entry:main`, `-h`.
- Named symbols under test include `main`.
- COFF/PE sections or records referenced include `.dir`, `.obj`, `.ll`, `.exe`, `.lto`, `.t1`, `.t2`.
- The source uses LLVM IR definitions, globals, comdats, attributes, or module flags as the input API for LTO-oriented lld behavior.

## Control Flow
- The lit flow begins with setup commands declared in the RUN lines, then feeds the generated artifacts to lld-link or LLVM inspection tools.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- At least one path intentionally expects link failure, so the diagnostic text is part of the asserted behavior.
- Observed FileCheck prefixes include `CHECK`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-readobj`, `FileCheck`, `opt`, `llvm-nm`, `not`, `mkdir`, `rm`.
- External test inputs referenced from this file include `%p/Inputs/thinlto.ll`.

## Integration Points
- Integrates the COFF driver with LLVM bitcode loading, LTO code generation, ThinLTO cache/output plumbing, and post-LTO symbol resolution.

## Risks
- LTO tests are sensitive to pass-pipeline changes, late materialization, cache permissions, and symbols that appear only after code generation.

## Test and Build Signals
- The file contains 21 RUN directive(s); the first directive is `rm -rf %t.dir/objpath && mkdir -p %t.dir/objpath`.
- The file contains 1 FileCheck expectation line(s); representative checks include `CHECK: Format: COFF-x86-64`.
- The test declares lit requirements: `; REQUIRES: x86`.
