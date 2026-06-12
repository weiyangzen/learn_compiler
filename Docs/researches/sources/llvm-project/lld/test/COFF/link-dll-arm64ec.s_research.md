# Research: sources/llvm-project/lld/test/COFF/link-dll-arm64ec.s

## Purpose
Exercises linking against a freshly produced DLL import library, including x86, x64, ARM64EC, stdcall/fastcall/vectorcall decorations, and generated import tables.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-filetype=obj`, `-triple=arm64ec-windows`, `-o`, `-machine:arm64ec`, `-dll`, `-noentry`, `-out:import.dll`, `-export:func`, `-export:func2=func`, `-export:func3=func`.
- Named symbols under test include `thunk`, `__icall_helper_arm64ec`, `func`, `data`.
- COFF/PE sections or records referenced include `.dir`, `.s`, `.obj`, `.dll`, `import.dll`, `.weak_anti_dep`, `.set`, `.test`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.
- The relevant PE structures are the export directory and the import library records emitted for exported symbols.

## Control Flow
- The lit flow first splits the combined test into temporary input files, so later commands can model multiple objects, DEF files, or archives from one source.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `llvm-readobj`, `FileCheck`, `split-file`, `rm`.
- Target triples include `arm64ec-windows`.
- Explicit COFF machine selections include `arm64ec`.
- External test inputs referenced from this file include `%S/Inputs/loadconfig-arm64ec.s`.

## Integration Points
- Integrates with lld COFF export parsing, export table layout, import-library writer behavior, and symbol decoration logic.
- Integrates with import-library reading/writing and PE import directory construction.
- Integrates with ARM64EC/ARM64X hybrid linking, machine-specific thunks, and architecture-specific unwind/load-config rules.

## Risks
- Architecture-specific relocation and unwind encodings create risk that a change valid on x64 breaks ARM64, ARM64EC, or ARM64X output.

## Test and Build Signals
- The file contains 10 RUN directive(s); the first directive is `split-file %s %t.dir && cd %t.dir`.
- There are no FileCheck lines in the file; success is determined by lit configuration side effects or command exit status in dependent tests.
- The test declares lit requirements: `REQUIRES: aarch64, x86`.
