# Research: sources/llvm-project/lld/test/MachO/lto-cgo.ll

## Purpose
This file is a Mach-O lld lit test for LTO code-generation optimization-level parsing and bounds checks.

## Important APIs and Data Structures
LLVM IR modules and bitcode objects are the primary data structures; the test drives full LTO or ThinLTO through `llvm-as`, `opt`, `llc`, and `%lld`. Important interfaces include Mach-O lld LTO options, ThinLTO module summaries, archive member resolution, cache-policy flags, and `-mllvm` pass/codegen forwarding. Representative symbols: `_start`.

## Control Flow
LLVM IR fixtures are converted to bitcode, ThinLTO summary objects, or native objects before the link step. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. Negative invocations are wrapped in `not` and pipe stderr to `FileCheck` so the expected failure mode is part of the contract. FileCheck prefixes drive separate assertions: `OPT`, `NOOPT`, `ERROR-O4`, `ERROR-CGO4`, `ERROR-O4,ERROR-CGO4`, `REQUIRES`, `RUN`.

## Dependencies
Tool dependencies visible in the file include `llvm-as`, `FileCheck`, `not`. Lit feature constraints include `x86`.

## Integration Points
This file sits at the boundary between the Mach-O frontend of lld and LLVM LTO code generation. It verifies that linker options, archive extraction, symbol visibility, temporary files, and ThinLTO cache policy survive the handoff into LLVM passes and back into Mach-O output.

## Risks
LTO tests can be sensitive to LLVM pass-pipeline changes, module-summary semantics, cache-key construction, and host filesystem timestamp behavior.

## Test and Build Signals
The file contains 28 lines and 13 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `OPT`, `NOOPT`, `ERROR-O4`, `ERROR-CGO4`, `ERROR-O4,ERROR-CGO4`, `REQUIRES`, `RUN`. It only runs when lit features match `x86`. Build signals come from assembling or optimizing LLVM IR and then linking through `%lld` or `ld.lld`.
