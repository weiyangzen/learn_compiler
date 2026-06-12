# Research: sources/llvm-project/lld/test/COFF/guardcf-align.s

## Purpose
Exercises Control Flow Guard related load-config metadata, including longjmp tables, EH continuation tables, warnings, thunk alignment, and LTO-discovered address-taken functions.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-p`, `-triple`, `-filetype=obj`, `-o`, `-out:`, `-entry:main`, `-guard:cf`, `-coff-load-config`.
- Named symbols under test include `@feat.00`, `feat.00`, `_load_config_used`, `main`.
- COFF/PE sections or records referenced include `.dir`, `.obj`, `.yaml`, `.exe`, `.rdata`, `.fill`, `.gfids$y`, `.symidx`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.
- The relevant PE data structure is the load-config directory, including CFG tables such as GuardFidTable, GuardIatTable, longjmp, or EH continuation arrays.

## Control Flow
- The lit flow begins with setup commands declared in the RUN lines, then feeds the generated artifacts to lld-link or LLVM inspection tools.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NOT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `yaml2obj`, `llvm-readobj`, `FileCheck`, `sed`, `mkdir`, `cat`.
- Target triples include `x86_64-windows-msvc`.
- External test inputs referenced from this file include `%p/Inputs/guardcf-align-foobar.yaml`.

## Integration Points
- Integrates with PE load-config emission and Control Flow Guard metadata collection from object sections and LTO outputs.

## Risks
- CFG table entries are address-sensitive; GC, ICF, thunk insertion, relocation width, and table alignment can silently produce invalid load-config metadata.

## Test and Build Signals
- The file contains 7 RUN directive(s); the first directive is `mkdir -p %t.dir`.
- The file contains 5 FileCheck expectation line(s); representative checks include `CHECK: GuardFidTable [`; `CHECK-NOT: 0x{{[0-9A-Fa-f]+[^0]$}}`; `CHECK: 0x{{[0-9A-Fa-f]+0$}}`.
- The test declares lit requirements: `# REQUIRES: x86`.
