# Research: sources/llvm-project/lld/test/MachO/lto-slp-vectorize-pm.ll

## Purpose
This file is a Mach-O lld lit test for new pass manager LTO pipeline choices for loop and SLP vectorization at each opt level.

## Important APIs and Data Structures
LLVM IR modules and bitcode objects are the primary data structures; the test drives full LTO or ThinLTO through `llvm-as`, `opt`, `llc`, and `%lld`. Important interfaces include Mach-O lld LTO options, ThinLTO module summaries, archive member resolution, cache-policy flags, and `-mllvm` pass/codegen forwarding.

## Control Flow
LLVM IR fixtures are converted to bitcode, ThinLTO summary objects, or native objects before the link step. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. FileCheck prefixes drive separate assertions: `CHECK-O0-SLP`, `CHECK-O0-LPV`, `CHECK-O1-SLP`, `CHECK-O1-LPV`, `CHECK-O2-SLP`, `CHECK-O2-LPV`, `CHECK-O3-SLP`, `CHECK-O3-LPV`, `REQUIRES`, `RUN`.

## Dependencies
Tool dependencies visible in the file include `opt`, `FileCheck`, `llvm-dis`. Lit feature constraints include `x86`.

## Integration Points
This file sits at the boundary between the Mach-O frontend of lld and LLVM LTO code generation. It verifies that linker options, archive extraction, symbol visibility, temporary files, and ThinLTO cache policy survive the handoff into LLVM passes and back into Mach-O output.

## Risks
LTO tests can be sensitive to LLVM pass-pipeline changes, module-summary semantics, cache-key construction, and host filesystem timestamp behavior.

## Test and Build Signals
The file contains 48 lines and 9 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `CHECK-O0-SLP`, `CHECK-O0-LPV`, `CHECK-O1-SLP`, `CHECK-O1-LPV`, `CHECK-O2-SLP`, `CHECK-O2-LPV`, `CHECK-O3-SLP`, `CHECK-O3-LPV`, `REQUIRES`, `RUN`, `CHECK-O0-SLP-NOT`, `CHECK-O1-SLP-NOT`. It only runs when lit features match `x86`. Build signals come from assembling or optimizing LLVM IR and then linking through `%lld` or `ld.lld`.
