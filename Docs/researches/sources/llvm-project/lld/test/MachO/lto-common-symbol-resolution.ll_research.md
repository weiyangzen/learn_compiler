# Research: sources/llvm-project/lld/test/MachO/lto-common-symbol-resolution.ll

## Purpose
This file is a Mach-O lld lit test for resolution precedence among common, defined, weak, and dylib symbols in LTO links. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
LLVM IR modules and bitcode objects are the primary data structures; the test drives full LTO or ThinLTO through `llvm-as`, `opt`, `llc`, and `%lld`. Important interfaces include Mach-O lld LTO options, ThinLTO module summaries, archive member resolution, cache-policy flags, and `-mllvm` pass/codegen forwarding. Representative symbols: `__DATA`, `__common`, `_foo`, `__data`. Representative sections or Mach-O names: `__DATA`, `__common`, `__data`.

## Control Flow
The test begins by splitting embedded fixtures into a temporary directory, keeping object, archive, dylib, and text-list inputs deterministic. Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. LLVM IR fixtures are converted to bitcode, ThinLTO summary objects, or native objects before the link step. Archive members are packed with `llvm-ar` to test lazy extraction and archive-search behavior. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. The produced Mach-O is inspected with object tools rather than executed, making binary layout and metadata the observable behavior. FileCheck prefixes drive separate assertions: `DEFINED`, `COMMON`, `WEAK-DEFINED`, `DYLIB`, `REQUIRES`, `RUN`.

## Dependencies
Tool dependencies visible in the file include `split-file`, `opt`, `llvm-mc`, `llvm-ar`, `llvm-objdump`, `FileCheck`. Lit feature constraints include `x86`. Embedded split-file fixtures include `common.ll`, `defined.ll`, `weak-defined.ll`, `weak-defined.s`, `libfoo.ll`, `refs-foo.ll`.

## Integration Points
This file sits at the boundary between the Mach-O frontend of lld and LLVM LTO code generation. It verifies that linker options, archive extraction, symbol visibility, temporary files, and ThinLTO cache policy survive the handoff into LLVM passes and back into Mach-O output.

## Risks
LTO tests can be sensitive to LLVM pass-pipeline changes, module-summary semantics, cache-key construction, and host filesystem timestamp behavior. The large number of RUN lines means a single fixture change can affect several independent assertions in one file.

## Test and Build Signals
The file contains 111 lines and 37 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `DEFINED`, `COMMON`, `WEAK-DEFINED`, `DYLIB`, `REQUIRES`, `RUN`. It only runs when lit features match `x86`. Build signals come from assembling or optimizing LLVM IR and then linking through `%lld` or `ld.lld`.
