# Research: sources/llvm-project/lld/test/MachO/lto-opt-level.ll

## Purpose
This file is a Mach-O lld lit test for --lto-O optimization-level effects on symbol preservation and code generation.

## Important APIs and Data Structures
LLVM IR modules and bitcode objects are the primary data structures; the test drives full LTO or ThinLTO through `llvm-as`, `opt`, `llc`, and `%lld`. Important interfaces include Mach-O lld LTO options, ThinLTO module summaries, archive member resolution, cache-policy flags, and `-mllvm` pass/codegen forwarding.

## Control Flow
LLVM IR fixtures are converted to bitcode, ThinLTO summary objects, or native objects before the link step. The produced Mach-O is inspected with object tools rather than executed, making binary layout and metadata the observable behavior. FileCheck prefixes drive separate assertions: `CHECK-O0`, `CHECK-O2`, `REQUIRES`, `RUN`, `CHECK-O2-NOT`.

## Dependencies
Tool dependencies visible in the file include `llvm-as`, `llvm-nm`, `FileCheck`. Lit feature constraints include `x86`.

## Integration Points
This file sits at the boundary between the Mach-O frontend of lld and LLVM LTO code generation. It verifies that linker options, archive extraction, symbol visibility, temporary files, and ThinLTO cache policy survive the handoff into LLVM passes and back into Mach-O output.

## Risks
LTO tests can be sensitive to LLVM pass-pipeline changes, module-summary semantics, cache-key construction, and host filesystem timestamp behavior.

## Test and Build Signals
The file contains 28 lines and 8 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `CHECK-O0`, `CHECK-O2`, `REQUIRES`, `RUN`, `CHECK-O2-NOT`. It only runs when lit features match `x86`. Build signals come from assembling or optimizing LLVM IR and then linking through `%lld` or `ld.lld`.
