# Research: sources/llvm-project/lld/test/COFF/lto-icf.ll

## Purpose
Exercises COFF LTO and ThinLTO integration in lld-link, covering code generation, archive extraction, cache handling, debug output, machine selection, pass options, and symbol resolution.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-o`, `-opt:icf`, `-dll`, `-noentry`, `-out:`, `-coff-exports`.
- Named symbols under test include `icf_ptr`, `icf_int`.
- COFF/PE sections or records referenced include `.e`, `.bc`, `.dll`.
- The source uses LLVM IR definitions, globals, comdats, attributes, or module flags as the input API for LTO-oriented lld behavior.
- The relevant PE structures are the export directory and the import library records emitted for exported symbols.
- The test is sensitive to lld section graph equivalence classes used by identical code folding and associative section retention.

## Control Flow
- The lit flow starts from LLVM IR or bitcode, using `llvm-as`, `opt`, or `llc` to produce LTO or native COFF inputs.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NOT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-readobj`, `FileCheck`, `llvm-as`, `opt`.

## Integration Points
- Integrates with lld COFF export parsing, export table layout, import-library writer behavior, and symbol decoration logic.
- Integrates the COFF driver with LLVM bitcode loading, LTO code generation, ThinLTO cache/output plumbing, and post-LTO symbol resolution.
- Integrates with mark-live garbage collection, associative COMDAT handling, and identical code folding decisions.

## Risks
- LTO tests are sensitive to pass-pipeline changes, late materialization, cache permissions, and symbols that appear only after code generation.
- ICF can over-fold if associative metadata, unwind records, exported symbols, or vtable identity constraints are not included in equivalence decisions.

## Test and Build Signals
- The file contains 3 RUN directive(s); the first directive is `llvm-as %s -o %t.bc`.
- The file contains 5 FileCheck expectation line(s); representative checks include `CHECK: Export {`; `CHECK:   RVA: 0x[[RVA:.*]]`; `CHECK: Export {`.
- The test declares lit requirements: `; REQUIRES: x86`.
