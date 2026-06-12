# Research: sources/llvm-project/lld/test/COFF/lto-arm64ec.ll

## Purpose
Exercises COFF LTO and ThinLTO integration in lld-link, covering code generation, archive extraction, cache handling, debug output, machine selection, pass options, and symbol resolution.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-o`, `-filetype=obj`, `-triple=arm64ec-windows`, `-machine:arm64ec`, `-out:`, `-subsystem:console`, `-d`.
- Named symbols under test include `mainCRTStartup`.
- COFF/PE sections or records referenced include `.obj`, `.s`, `.exe`, `.hexpthk`.
- The source uses LLVM IR definitions, globals, comdats, attributes, or module flags as the input API for LTO-oriented lld behavior.

## Control Flow
- The lit flow starts from LLVM IR or bitcode, using `llvm-as`, `opt`, or `llc` to produce LTO or native COFF inputs.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `llvm-as`, `rm`.
- Target triples include `arm64ec-windows`.
- Explicit COFF machine selections include `arm64ec`.
- External test inputs referenced from this file include `%S/Inputs/loadconfig-arm64ec.s`.

## Integration Points
- Integrates the COFF driver with LLVM bitcode loading, LTO code generation, ThinLTO cache/output plumbing, and post-LTO symbol resolution.
- Integrates with ARM64EC/ARM64X hybrid linking, machine-specific thunks, and architecture-specific unwind/load-config rules.

## Risks
- LTO tests are sensitive to pass-pipeline changes, late materialization, cache permissions, and symbols that appear only after code generation.
- Architecture-specific relocation and unwind encodings create risk that a change valid on x64 breaks ARM64, ARM64EC, or ARM64X output.

## Test and Build Signals
- The file contains 4 RUN directive(s); the first directive is `llvm-as %s -o %t.obj`.
- The file contains 12 FileCheck expectation line(s); representative checks include `CHECK:      0000000140001000 <.text>:`; `CHECK-NEXT: 140001000: 00000009     udf     #0x9`; `CHECK-NEXT: 140001004: 52800020     mov     w0, #0x1                // =1`.
- The test declares lit requirements: `; REQUIRES: aarch64, x86`.
