# Research: sources/llvm-project/lld/test/COFF/libcall-archive.ll

## Purpose
Verifies LTO-generated libcalls can trigger archive member extraction after code generation introduces late undefined references.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-f`, `-o`, `-filetype=obj`, `-triple=i686-unknown-windows`, `-out:`, `-subsystem:console`, `-entry:start`, `-safeseh:no`, `-lldmap:-`.
- Named symbols under test include `start`.
- COFF/PE sections or records referenced include `.a`, `.obj`, `.ll`, `.s`, `.exe`, `.memcpy`, `.p0`, `.i64`.
- The source uses LLVM IR definitions, globals, comdats, attributes, or module flags as the input API for LTO-oriented lld behavior.

## Control Flow
- The lit flow begins with setup commands declared in the RUN lines, then feeds the generated artifacts to lld-link or LLVM inspection tools.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- Observed FileCheck prefixes include `CHECK-NOT`, `CHECK`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `FileCheck`, `llvm-as`, `rm`.
- Target triples include `i686-unknown-windows`.
- External test inputs referenced from this file include `%S/Inputs/libcall-archive.ll`, `%S/Inputs/libcall-archive.s`.

## Integration Points
- Integrates the COFF driver with LLVM bitcode loading, LTO code generation, ThinLTO cache/output plumbing, and post-LTO symbol resolution.

## Risks
- The main risk is accidental drift between the focused lit scenario and the COFF driver behavior it is intended to lock down.

## Test and Build Signals
- The file contains 6 RUN directive(s); the first directive is `rm -f %t.a`.
- The file contains 3 FileCheck expectation line(s); representative checks include `CHECK-NOT: ___sync_val_compare_and_swap_8`; `CHECK: _start`; `CHECK: _memcpy`.
- The test declares lit requirements: `; REQUIRES: x86`.
