# Research: sources/llvm-project/lld/test/COFF/guardcf-lto.ll

## Purpose
Exercises Control Flow Guard related load-config metadata, including longjmp tables, EH continuation tables, warnings, thunk alignment, and LTO-discovered address-taken functions.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-e`, `-def:`, `-out:`, `-machine:x64`, `-triple`, `-filetype=obj`, `-o`, `-entry:main`, `-guard:cf`, `-dll`.
- Named symbols under test include `main`, `my_handler`.
- COFF/PE sections or records referenced include `.lib`, `.s`, `.ldcfg`, `.obj`, `.bc`, `.dll`.
- The source uses LLVM IR definitions, globals, comdats, attributes, or module flags as the input API for LTO-oriented lld behavior.
- The relevant PE data structure is the load-config directory, including CFG tables such as GuardFidTable, GuardIatTable, longjmp, or EH continuation arrays.

## Control Flow
- The lit flow begins with setup commands declared in the RUN lines, then feeds the generated artifacts to lld-link or LLVM inspection tools.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `llvm-readobj`, `FileCheck`, `llvm-as`, `rm`.
- Target triples include `x86_64-windows-msvc`.
- Explicit COFF machine selections include `x64`.
- External test inputs referenced from this file include `%S/Inputs/loadconfig-cfg-x64.s`.

## Integration Points
- Integrates with PE load-config emission and Control Flow Guard metadata collection from object sections and LTO outputs.
- Integrates the COFF driver with LLVM bitcode loading, LTO code generation, ThinLTO cache/output plumbing, and post-LTO symbol resolution.

## Risks
- CFG table entries are address-sensitive; GC, ICF, thunk insertion, relocation width, and table alignment can silently produce invalid load-config metadata.
- LTO tests are sensitive to pass-pipeline changes, late materialization, cache permissions, and symbols that appear only after code generation.

## Test and Build Signals
- The file contains 6 RUN directive(s); the first directive is `echo -e 'LIBRARY library\nEXPORTS\n  do_indirect_call\n' > %t.def`.
- The file contains 13 FileCheck expectation line(s); representative checks include `CHECK:      LoadConfig [`; `CHECK:        GuardCFFunctionTable: 0x{{[^0].*}}`; `CHECK-NEXT:   GuardCFFunctionCount: 2`.
- The test declares lit requirements: `; REQUIRES: x86`.
