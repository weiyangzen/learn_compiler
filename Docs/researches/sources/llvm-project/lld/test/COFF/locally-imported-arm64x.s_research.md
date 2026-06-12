# Research: sources/llvm-project/lld/test/COFF/locally-imported-arm64x.s

## Purpose
Checks warnings for symbols that are both locally defined and imported, including ARM64X paired objects and multiple importers.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-filetype=obj`, `-triple=aarch64-windows`, `-o`, `-triple=arm64ec-windows`, `-machine:arm64x`, `-dll`, `-noentry`, `-out:`, `-check-prefix=WARN`, `-hex-dump=.test`.
- Named symbols under test include `func`.
- COFF/PE sections or records referenced include `.arm64`, `.obj`, `.arm64ec`, `.dll`, `.test`, `.rdata`, `.rva`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.

## Control Flow
- The lit flow starts by assembling this source into one or more COFF objects with `llvm-mc`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `llvm-readobj`, `FileCheck`, `rm`.
- Target triples include `aarch64-windows`, `arm64ec-windows`.
- Explicit COFF machine selections include `arm64x`.

## Integration Points
- Integrates with import-library reading/writing and PE import directory construction.
- Integrates with ARM64EC/ARM64X hybrid linking, machine-specific thunks, and architecture-specific unwind/load-config rules.

## Risks
- Architecture-specific relocation and unwind encodings create risk that a change valid on x64 breaks ARM64, ARM64EC, or ARM64X output.

## Test and Build Signals
- The file contains 6 RUN directive(s); the first directive is `llvm-mc -filetype=obj -triple=aarch64-windows %s -o %t.arm64.obj`.
- There are no FileCheck lines in the file; success is determined by lit configuration side effects or command exit status in dependent tests.
- The test declares lit requirements: `// REQUIRES: aarch64`.
