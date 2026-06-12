# Research: sources/llvm-project/lld/test/COFF/lto-chkstk.ll

## Purpose
Exercises COFF LTO and ThinLTO integration in lld-link, covering code generation, archive extraction, cache handling, debug output, machine selection, pass options, and symbol resolution.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-p`, `-o`, `-triple=x86_64-pc-windows-msvc`, `-filetype=obj`, `-f`, `/out:`, `/entry:main`, `/subsystem:console`.
- Named symbols under test include `main`.
- COFF/PE sections or records referenced include `.dir`, `.obj`, `.s`, `.lib`, `.exe`.
- The source uses LLVM IR definitions, globals, comdats, attributes, or module flags as the input API for LTO-oriented lld behavior.

## Control Flow
- The lit flow begins with setup commands declared in the RUN lines, then feeds the generated artifacts to lld-link or LLVM inspection tools.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `llvm-as`, `mkdir`, `rm`.
- Target triples include `x86_64-pc-windows-msvc`.
- External test inputs referenced from this file include `%S/Inputs/lto-chkstk-foo.s`, `%S/Inputs/lto-chkstk-chkstk.s`.

## Integration Points
- Integrates the COFF driver with LLVM bitcode loading, LTO code generation, ThinLTO cache/output plumbing, and post-LTO symbol resolution.

## Risks
- LTO tests are sensitive to pass-pipeline changes, late materialization, cache permissions, and symbols that appear only after code generation.

## Test and Build Signals
- The file contains 7 RUN directive(s); the first directive is `mkdir -p %t.dir`.
- There are no FileCheck lines in the file; success is determined by lit configuration side effects or command exit status in dependent tests.
- The test declares lit requirements: `; REQUIRES: x86`.
