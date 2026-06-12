# Research: sources/llvm-project/lld/test/COFF/lto-late-personality.ll

## Purpose
Exercises COFF LTO and ThinLTO integration in lld-link, covering code generation, archive extraction, cache handling, debug output, machine selection, pass options, and symbol resolution.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-rf`, `-o`, `/entry:entry`, `/out:`, `/subsystem:console`, `/opt:lldlto=0`, `/debug:symtab`.
- Named symbols under test include `entry`, `other`, `__C_specific_handler`.
- COFF/PE sections or records referenced include `.dir`, `.ll`, `.main`, `.obj`, `.other`, `.personality`, `.lib`, `.exe`.
- The source uses LLVM IR definitions, globals, comdats, attributes, or module flags as the input API for LTO-oriented lld behavior.

## Control Flow
- The lit flow begins with setup commands declared in the RUN lines, then feeds the generated artifacts to lld-link or LLVM inspection tools.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- At least one path intentionally expects link failure, so the diagnostic text is part of the asserted behavior.
- Observed FileCheck prefixes include `CHECK`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `FileCheck`, `llvm-as`, `opt`, `split-file`, `env`, `not`, `rm`.
- The test depends on the `LLD_IN_TEST` environment convention to expose deterministic test diagnostics or fatal-error behavior.

## Integration Points
- Integrates the COFF driver with LLVM bitcode loading, LTO code generation, ThinLTO cache/output plumbing, and post-LTO symbol resolution.
- Integrates with CodeView/PDB generation, debug section retention, and debug symbol filtering after GC or import resolution.

## Risks
- LTO tests are sensitive to pass-pipeline changes, late materialization, cache permissions, and symbols that appear only after code generation.
- Negative diagnostics must remain precise enough for FileCheck while avoiding wording churn that obscures the underlying validation contract.

## Test and Build Signals
- The file contains 7 RUN directive(s); the first directive is `rm -rf %t.dir`.
- The file contains 1 FileCheck expectation line(s); representative checks include `CHECK: error: LTO object file lto-late-personality.ll.tmp.personality.lib(lto-late-persona`.
- The test declares lit requirements: `; REQUIRES: x86`.
