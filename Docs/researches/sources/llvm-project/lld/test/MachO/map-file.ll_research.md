# Research: sources/llvm-project/lld/test/MachO/map-file.ll

## Purpose
This file is a Mach-O lld lit test for map-file ordering and symbol attribution for LTO objects. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
LLVM IR modules and bitcode objects are the primary data structures; the test drives full LTO or ThinLTO through `llvm-as`, `opt`, `llc`, and `%lld`. The main data structure is lld's map-file stream, which attributes output addresses and sizes back to archive members, object files, sections, and symbols. Representative symbols: `_foo`, `_bar`, `_maybe_weak`.

## Control Flow
The test begins by splitting embedded fixtures into a temporary directory, keeping object, archive, dylib, and text-list inputs deterministic. LLVM IR fixtures are converted to bitcode, ThinLTO summary objects, or native objects before the link step. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. FileCheck prefixes drive separate assertions: `FOOBAR`, `BARFOO`, `LTO`, `REQUIRES`, `RUN`, `FOOBAR-NEXT`, `BARFOO-NEXT`, `LTO-NEXT`.

## Dependencies
Tool dependencies visible in the file include `split-file`, `not`, `opt`, `FileCheck`, `llvm-as`. Lit feature constraints include `x86`. Embedded split-file fixtures include `foo.ll`, `bar.ll`.

## Integration Points
The test integrates input-section layout, symbol resolution, archive extraction, LTO materialization, and the map-file writer. Its output is consumed by tooling and developers who need stable attribution from output addresses back to inputs.

## Risks
Map-file tests are sensitive to layout, ICF, literal merging, archive extraction, and symbol stripping choices.

## Test and Build Signals
The file contains 93 lines and 13 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `FOOBAR`, `BARFOO`, `LTO`, `REQUIRES`, `RUN`, `FOOBAR-NEXT`, `BARFOO-NEXT`, `LTO-NEXT`. It only runs when lit features match `x86`. Build signals come from assembling or optimizing LLVM IR and then linking through `%lld` or `ld.lld`.
