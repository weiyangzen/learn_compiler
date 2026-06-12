# Research: sources/llvm-project/lld/test/COFF/lto-arm64x.ll

## Purpose
Exercises COFF LTO and ThinLTO integration in lld-link, covering code generation, archive extraction, cache handling, debug output, machine selection, pass options, and symbol resolution.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-o`, `-filetype=obj`, `-triple=aarch64-windows`, `-triple=arm64ec-windows`, `-machine:arm64x`, `-out:out.exe`, `-subsystem:console`, `-d`.
- Named symbols under test include `mainCRTStartup`.
- COFF/PE sections or records referenced include `.dir`, `.ll`, `.obj`, `.s`, `.exe`, `.hexpthk`.
- The source uses LLVM IR definitions, globals, comdats, attributes, or module flags as the input API for LTO-oriented lld behavior.

## Control Flow
- The lit flow first splits the combined test into temporary input files, so later commands can model multiple objects, DEF files, or archives from one source.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `llvm-as`, `split-file`, `rm`.
- Target triples include `aarch64-windows`, `arm64ec-windows`.
- Explicit COFF machine selections include `arm64x`.
- External test inputs referenced from this file include `%S/Inputs/loadconfig-arm64.s`, `%S/Inputs/loadconfig-arm64ec.s`.

## Integration Points
- Integrates the COFF driver with LLVM bitcode loading, LTO code generation, ThinLTO cache/output plumbing, and post-LTO symbol resolution.
- Integrates with ARM64EC/ARM64X hybrid linking, machine-specific thunks, and architecture-specific unwind/load-config rules.

## Risks
- LTO tests are sensitive to pass-pipeline changes, late materialization, cache permissions, and symbols that appear only after code generation.
- Architecture-specific relocation and unwind encodings create risk that a change valid on x64 breaks ARM64, ARM64EC, or ARM64X output.

## Test and Build Signals
- The file contains 7 RUN directive(s); the first directive is `split-file %s %t.dir && cd %t.dir`.
- The file contains 15 FileCheck expectation line(s); representative checks include `CHECK:      0000000140001000 <.text>:`; `CHECK-NEXT: 140001000: 52800020     mov     w0, #0x1                // =1`; `CHECK-NEXT: 140001004: d65f03c0     ret`.
- The test declares lit requirements: `; REQUIRES: aarch64, x86`.
