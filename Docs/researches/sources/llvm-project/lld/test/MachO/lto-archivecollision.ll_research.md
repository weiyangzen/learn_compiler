# Research: sources/llvm-project/lld/test/MachO/lto-archivecollision.ll

## Purpose
This file is a Mach-O lld lit test for ThinLTO cache/object naming when archives contain members with colliding names. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
LLVM IR modules and bitcode objects are the primary data structures; the test drives full LTO or ThinLTO through `llvm-as`, `opt`, `llc`, and `%lld`. Important interfaces include Mach-O lld LTO options, ThinLTO module summaries, archive member resolution, cache-policy flags, and `-mllvm` pass/codegen forwarding. Representative symbols: `_foo`, `_bar`.

## Control Flow
The test begins by splitting embedded fixtures into a temporary directory, keeping object, archive, dylib, and text-list inputs deterministic. LLVM IR fixtures are converted to bitcode, ThinLTO summary objects, or native objects before the link step. Archive members are packed with `llvm-ar` to test lazy extraction and archive-search behavior. FileCheck prefixes drive separate assertions: `SAME-ARCHIVE`, `DIFFERENT-ARCHIVES`, `REQUIRES`, `RUN`, `SAME-ARCHIVE-NEXT`, `DIFFERENT-ARCHIVES-NEXT`.

## Dependencies
Tool dependencies visible in the file include `split-file`, `opt`, `llvm-ar`, `FileCheck`. Lit feature constraints include `x86`. Embedded split-file fixtures include `main.ll`, `foo.ll`, `bar.ll`.

## Integration Points
This file sits at the boundary between the Mach-O frontend of lld and LLVM LTO code generation. It verifies that linker options, archive extraction, symbol visibility, temporary files, and ThinLTO cache policy survive the handoff into LLVM passes and back into Mach-O output.

## Risks
LTO tests can be sensitive to LLVM pass-pipeline changes, module-summary semantics, cache-key construction, and host filesystem timestamp behavior.

## Test and Build Signals
The file contains 56 lines and 12 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `SAME-ARCHIVE`, `DIFFERENT-ARCHIVES`, `REQUIRES`, `RUN`, `SAME-ARCHIVE-NEXT`, `DIFFERENT-ARCHIVES-NEXT`. It only runs when lit features match `x86`. Build signals come from assembling or optimizing LLVM IR and then linking through `%lld` or `ld.lld`.
