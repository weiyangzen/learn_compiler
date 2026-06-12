# Research: sources/llvm-project/lld/test/COFF/gc-dwarf-eh.s

## Purpose
Verifies that section garbage collection interacts correctly with DWARF debug and exception-handling metadata without retaining dead code unnecessarily.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-triple=i686-windows-gnu`, `-filetype=obj`, `-o`, `-lldmingw`, `-lldmap:`, `-out:`, `-opt:ref`, `-entry:main`, `-verbose`, `-check-prefix=MAP`.
- Named symbols under test include `_main`, `___gxx_personality_v0`, `_unused`.
- COFF/PE sections or records referenced include `.obj`, `.map`, `.exe`, `.s`, `.tmp`, `.cfi_startproc`, `.cfi_personality`, `.cfi_endproc`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.

## Control Flow
- The lit flow starts by assembling this source into one or more COFF objects with `llvm-mc`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- Observed FileCheck prefixes include `CHECK`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `FileCheck`, `opt`, `sed`.
- Target triples include `i686-windows-gnu`.

## Integration Points
- Integrates with mark-live garbage collection, associative COMDAT handling, and identical code folding decisions.

## Risks
- The main risk is accidental drift between the focused lit scenario and the COFF driver behavior it is intended to lock down.

## Test and Build Signals
- The file contains 3 RUN directive(s); the first directive is `llvm-mc -triple=i686-windows-gnu %s -filetype=obj -o %t.obj`.
- The file contains 1 FileCheck expectation line(s); representative checks include `CHECK: Discarded _unused`.
- The test declares lit requirements: `# REQUIRES: x86`.
