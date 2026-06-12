# Research: sources/llvm-project/lld/test/COFF/lto-parallel.ll

## Purpose
Exercises COFF LTO and ThinLTO integration in lld-link, covering code generation, archive extraction, cache handling, debug output, machine selection, pass options, and symbol resolution.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-o`, `-opt:noicf`, `/out:`, `/entry:foo`, `/include:bar`, `/opt:lldltopartitions=2`, `/subsystem:console`, `/lldmap:`, `/debug`, `/pdb:`.
- Named symbols under test include `foo`, `bar`.
- COFF/PE sections or records referenced include `.obj`, `.exe`, `.map`, `.pdb`, `.ll`, `.tmp`, `.lto`.
- The source uses LLVM IR definitions, globals, comdats, attributes, or module flags as the input API for LTO-oriented lld behavior.
- The debug data structures are CodeView/PDB streams such as publics, globals, frame data, inlinee lines, and symbol records.

## Control Flow
- The lit flow starts from LLVM IR or bitcode, using `llvm-as`, `opt`, or `llc` to produce LTO or native COFF inputs.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `FileCheck`, `llvm-as`, `opt`, `llvm-pdbutil`.

## Integration Points
- Integrates the COFF driver with LLVM bitcode loading, LTO code generation, ThinLTO cache/output plumbing, and post-LTO symbol resolution.
- Integrates with CodeView/PDB generation, debug section retention, and debug symbol filtering after GC or import resolution.

## Risks
- LTO tests are sensitive to pass-pipeline changes, late materialization, cache permissions, and symbols that appear only after code generation.

## Test and Build Signals
- The file contains 4 RUN directive(s); the first directive is `llvm-as -o %t.obj %s`.
- The file contains 6 FileCheck expectation line(s); representative checks include `CHECK: lto-parallel.ll.tmp.exe.lto.obj:`; `CHECK: lto-parallel.ll.tmp.exe.lto.obj:`; `CHECK-NEXT: foo`.
- The test declares lit requirements: `; REQUIRES: x86`.
