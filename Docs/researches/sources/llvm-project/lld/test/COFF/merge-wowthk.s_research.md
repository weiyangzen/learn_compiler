# Research: sources/llvm-project/lld/test/COFF/merge-wowthk.s

## Purpose
Checks ARM64EC/ARM64X WOW thunk section merging and symbol preservation when hybrid objects are linked.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-filetype=obj`, `-triple=arm64ec-windows`, `-o`, `-triple=aarch64-windows`, `-out:`, `-machine:arm64ec`, `-dll`, `-noentry`, `-d`, `-check-prefix=DISASM`.
- Named symbols under test include `arm64ec_func_sym`, `wowthk_sym`.
- COFF/PE sections or records referenced include `.obj`, `.s`, `.wowthk`, `.dll`, `.p2align`, `.wowthk$aa`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.

## Control Flow
- The lit flow starts by assembling this source into one or more COFF objects with `llvm-mc`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `not`, `rm`.
- Target triples include `arm64ec-windows`, `aarch64-windows`.
- Explicit COFF machine selections include `arm64ec`, `arm64`.
- External test inputs referenced from this file include `%S/Inputs/loadconfig-arm64ec.s`.

## Integration Points
- Integrates with ARM64EC/ARM64X hybrid linking, machine-specific thunks, and architecture-specific unwind/load-config rules.

## Risks
- Architecture-specific relocation and unwind encodings create risk that a change valid on x64 breaks ARM64, ARM64EC, or ARM64X output.

## Test and Build Signals
- The file contains 7 RUN directive(s); the first directive is `llvm-mc -filetype=obj -triple=arm64ec-windows %s -o %t-arm64ec.obj`.
- There are no FileCheck lines in the file; success is determined by lit configuration side effects or command exit status in dependent tests.
- The test declares lit requirements: `// REQUIRES: aarch64`.
