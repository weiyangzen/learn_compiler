# Research: sources/llvm-project/lld/test/MachO/load-hidden.ll

## Purpose
This file is a Mach-O lld lit test for archive extraction semantics for hidden LTO symbols. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
LLVM IR modules and bitcode objects are the primary data structures; the test drives full LTO or ThinLTO through `llvm-as`, `opt`, `llc`, and `%lld`. The checked APIs are Mach-O writer/linker options, load-command generation, symbol-table policy, dyld info, and output layout inspection tools. Representative symbols: `_foo`.

## Control Flow
The test begins by splitting embedded fixtures into a temporary directory, keeping object, archive, dylib, and text-list inputs deterministic. LLVM IR fixtures are converted to bitcode, ThinLTO summary objects, or native objects before the link step. Archive members are packed with `llvm-ar` to test lazy extraction and archive-search behavior. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. The produced Mach-O is inspected with object tools rather than executed, making binary layout and metadata the observable behavior. FileCheck prefixes drive separate assertions: `REQUIRES`, `RUN`, `CHECK`.

## Dependencies
Tool dependencies visible in the file include `split-file`, `llvm-as`, `llvm-ar`, `llvm-nm`, `FileCheck`. Lit feature constraints include `x86`. Embedded split-file fixtures include `archive.ll`, `obj.ll`.

## Integration Points
This test ties Mach-O driver options to object writing and inspection. It serves as a regression point for ABI-visible output that spans parsing, layout, symbol policy, and metadata emission.

## Risks
The test checks ABI-visible Mach-O details, so unrelated writer or layout changes can require deliberate expectation updates.

## Test and Build Signals
The file contains 28 lines and 6 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `REQUIRES`, `RUN`, `CHECK`. It only runs when lit features match `x86`. Build signals come from assembling or optimizing LLVM IR and then linking through `%lld` or `ld.lld`.
