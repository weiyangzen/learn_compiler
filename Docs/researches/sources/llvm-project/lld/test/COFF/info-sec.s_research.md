# Research: sources/llvm-project/lld/test/COFF/info-sec.s

## Purpose
Ensures informational COFF sections marked for removal do not appear as output image sections.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-filetype=obj`, `-triple=x86_64-windows`, `-o`, `-machine:amd64`, `-dll`, `-noentry`, `-out:`, `-headers`.
- COFF/PE sections or records referenced include `.obj`, `.dll`, `.test`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.

## Control Flow
- The lit flow starts by assembling this source into one or more COFF objects with `llvm-mc`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK-NOT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `llvm-readobj`, `FileCheck`.
- Target triples include `x86_64-windows`.
- Explicit COFF machine selections include `amd64`.

## Integration Points
- Integrates with the COFF lld regression suite through lit substitutions, temporary artifacts, and FileCheck-based output validation.

## Risks
- The main risk is accidental drift between the focused lit scenario and the COFF driver behavior it is intended to lock down.

## Test and Build Signals
- The file contains 3 RUN directive(s); the first directive is `llvm-mc -filetype=obj -triple=x86_64-windows %s -o %t.obj`.
- The file contains 1 FileCheck expectation line(s); representative checks include `CHECK-NOT: Name: .test`.
- The test declares lit requirements: `// REQUIRES: x86`.
