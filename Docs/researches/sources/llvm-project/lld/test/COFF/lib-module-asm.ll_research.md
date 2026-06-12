# Research: sources/llvm-project/lld/test/COFF/lib-module-asm.ll

## Purpose
Covers archive/library extraction from LLVM bitcode that contains module-level assembly, making sure lld can materialize the needed object code.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-f`, `-o`, `/lib`, `/out:`, `-M`.
- Named symbols under test include `global_asm_sym`.
- COFF/PE sections or records referenced include `.lib`, `.obj`, `.ll`, `.tmp`.
- The source uses LLVM IR definitions, globals, comdats, attributes, or module flags as the input API for LTO-oriented lld behavior.

## Control Flow
- The lit flow begins with setup commands declared in the RUN lines, then feeds the generated artifacts to lld-link or LLVM inspection tools.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `FileCheck`, `llvm-as`, `llvm-nm`, `rm`.

## Integration Points
- Integrates the COFF driver with LLVM bitcode loading, LTO code generation, ThinLTO cache/output plumbing, and post-LTO symbol resolution.

## Risks
- The main risk is accidental drift between the focused lit scenario and the COFF driver behavior it is intended to lock down.

## Test and Build Signals
- The file contains 4 RUN directive(s); the first directive is `rm -f %t.lib`.
- The file contains 6 FileCheck expectation line(s); representative checks include `CHECK: Archive map`; `CHECK-NEXT: global_asm_sym in {{.*}}lib-module-asm.ll.tmp.obj`; `CHECK: lib-module-asm.ll.tmp.obj:{{$}}`.
- The test declares lit requirements: `; REQUIRES: x86`.
