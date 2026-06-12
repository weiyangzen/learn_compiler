# Research: sources/llvm-project/lld/test/COFF/inferasanlibs-drectve.s

## Purpose
Checks that the `.drectve` `inferasanlibs` option is recognized in the COFF driver path without producing spurious unknown-option diagnostics.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-triple=x86_64-windows`, `-filetype=obj`, `-o`, `-dll`, `-out:`, `-entry:entry`, `-subsystem:console`, `-allow-empty`, `-ignore-case`.
- Named symbols under test include `entry`.
- COFF/PE sections or records referenced include `.obj`, `.dll`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.

## Control Flow
- The lit flow starts by assembling this source into one or more COFF objects with `llvm-mc`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- Observed FileCheck prefixes include `CHECK-NOT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `FileCheck`, `not`.
- Target triples include `x86_64-windows`.

## Integration Points
- Integrates with the COFF lld regression suite through lit substitutions, temporary artifacts, and FileCheck-based output validation.

## Risks
- The main risk is accidental drift between the focused lit scenario and the COFF driver behavior it is intended to lock down.

## Test and Build Signals
- The file contains 2 RUN directive(s); the first directive is `llvm-mc -triple=x86_64-windows %s -filetype=obj -o %t.obj`.
- The file contains 3 FileCheck expectation line(s); representative checks include `CHECK-NOT: ignoring unknown argument`; `CHECK-NOT: inferasanlibs`; `CHECK-NOT: is not allowed in .drectve`.
- The test declares lit requirements: `# REQUIRES: x86`.
