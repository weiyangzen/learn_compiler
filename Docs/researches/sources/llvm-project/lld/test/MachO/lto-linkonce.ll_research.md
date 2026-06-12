# Research: sources/llvm-project/lld/test/MachO/lto-linkonce.ll

## Purpose
This file is a Mach-O lld lit test for linkonce_odr selection under different LTO object orders. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
LLVM IR modules and bitcode objects are the primary data structures; the test drives full LTO or ThinLTO through `llvm-as`, `opt`, `llc`, and `%lld`. Important interfaces include Mach-O lld LTO options, ThinLTO module summaries, archive member resolution, cache-policy flags, and `-mllvm` pass/codegen forwarding. Representative symbols: `__TEXT`, `_foo`. Representative sections or Mach-O names: `__TEXT`.

## Control Flow
The test begins by splitting embedded fixtures into a temporary directory, keeping object, archive, dylib, and text-list inputs deterministic. LLVM IR fixtures are converted to bitcode, ThinLTO summary objects, or native objects before the link step. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. The produced Mach-O is inspected with object tools rather than executed, making binary layout and metadata the observable behavior. FileCheck prefixes drive separate assertions: `FIRST`, `SECOND`, `REQUIRES`, `RUN`.

## Dependencies
Tool dependencies visible in the file include `split-file`, `opt`, `llvm-objdump`, `FileCheck`. Lit feature constraints include `x86`. Embedded split-file fixtures include `first.ll`, `second.ll`.

## Integration Points
This file sits at the boundary between the Mach-O frontend of lld and LLVM LTO code generation. It verifies that linker options, archive extraction, symbol visibility, temporary files, and ThinLTO cache policy survive the handoff into LLVM passes and back into Mach-O output.

## Risks
LTO tests can be sensitive to LLVM pass-pipeline changes, module-summary semantics, cache-key construction, and host filesystem timestamp behavior.

## Test and Build Signals
The file contains 29 lines and 7 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `FIRST`, `SECOND`, `REQUIRES`, `RUN`. It only runs when lit features match `x86`. Build signals come from assembling or optimizing LLVM IR and then linking through `%lld` or `ld.lld`.
