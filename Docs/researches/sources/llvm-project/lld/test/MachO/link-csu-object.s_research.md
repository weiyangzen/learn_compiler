# Research: sources/llvm-project/lld/test/MachO/link-csu-object.s

## Purpose
This file is a Mach-O lld lit test for support for -l lookup of explicit object files such as startup/csu-style objects.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The core APIs under test are ld64-compatible search options such as `-l`, `-L`, `-F`, `@rpath`, `@loader_path`, and `@executable_path`. Representative symbols: `_main`, `_print_hello`.

## Control Flow
Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. The produced Mach-O is inspected with object tools rather than executed, making binary layout and metadata the observable behavior. FileCheck prefixes drive separate assertions: `REQUIRES`, `RUN`, `CHECK`.

## Dependencies
Tool dependencies visible in the file include `llvm-mc`, `llvm-nm`, `FileCheck`. Lit feature constraints include `x86`. The test also depends on adjacent `Inputs` fixtures from the Mach-O test directory.

## Integration Points
This test covers the driver/library-search layer and the Mach-O input graph. It verifies that command-line search paths, install names, relative loader tokens, and lazy archive or dylib loading cooperate before symbol resolution begins.

## Risks
Search-path tests are vulnerable to platform path semantics, symlink behavior, duplicate library names, and ordering differences in lazy loading.

## Test and Build Signals
The file contains 14 lines and 5 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `REQUIRES`, `RUN`, `CHECK`. It only runs when lit features match `x86`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
