# Research: sources/llvm-project/lld/test/COFF/gc-dwarf-eh-arm64x.s

## Purpose
Verifies that section garbage collection interacts correctly with DWARF debug and exception-handling metadata without retaining dead code unnecessarily.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-triple=aarch64-windows-gnu`, `-filetype=obj`, `-o`, `-triple=arm64ec-windows-gnu`, `-machine:arm64x`, `-lldmingw`, `-out:`, `-opt:ref`, `-entry:main`, `-verbose`.
- Named symbols under test include `main`, `__gxx_personality_v0`, `unused`.
- COFF/PE sections or records referenced include `.obj`, `.exe`, `.cfi_startproc`, `.cfi_personality`, `.cfi_endproc`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.

## Control Flow
- The lit flow starts by assembling this source into one or more COFF objects with `llvm-mc`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `opt`, `not`, `sed`, `rm`.
- Target triples include `aarch64-windows-gnu`, `arm64ec-windows-gnu`.
- Explicit COFF machine selections include `arm64x`.

## Integration Points
- Integrates with mark-live garbage collection, associative COMDAT handling, and identical code folding decisions.
- Integrates with ARM64EC/ARM64X hybrid linking, machine-specific thunks, and architecture-specific unwind/load-config rules.

## Risks
- Architecture-specific relocation and unwind encodings create risk that a change valid on x64 breaks ARM64, ARM64EC, or ARM64X output.

## Test and Build Signals
- The file contains 4 RUN directive(s); the first directive is `llvm-mc -triple=aarch64-windows-gnu %s -filetype=obj -o %t-arm64.obj`.
- The file contains 1 FileCheck expectation line(s); representative checks include `CHECK: Discarded unused`.
- The test declares lit requirements: `# REQUIRES: aarch64`.
