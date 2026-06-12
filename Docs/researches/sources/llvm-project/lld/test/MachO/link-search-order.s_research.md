# Research: sources/llvm-project/lld/test/MachO/link-search-order.s

## Purpose
This file is a Mach-O lld lit test for search precedence among dylibs, archives, framework directories, and -l/-F options.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The core APIs under test are ld64-compatible search options such as `-l`, `-L`, `-F`, `@rpath`, `@loader_path`, and `@executable_path`. Representative symbols: `__TEXT`, `__text`, `_main`, `_hello_world`, `_hello_its_me`, `_goodbye_world`. Representative sections or Mach-O names: `__TEXT`, `__text`.

## Control Flow
Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. Archive members are packed with `llvm-ar` to test lazy extraction and archive-search behavior. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. Negative invocations are wrapped in `not` and pipe stderr to `FileCheck` so the expected failure mode is part of the contract. The produced Mach-O is inspected with object tools rather than executed, making binary layout and metadata the observable behavior. FileCheck prefixes drive separate assertions: `ARCHIVESEARCH`, `ARCHIVE`, `DYLIB`, `DYLIBSEARCH`, `FRAMEWORKSEARCH`, `REQUIRES`, `RUN`, `DYLIBSEARCH-NEXT`, `ARCHIVE-NOT`, `ARCHIVESEARCH-NEXT`.

## Dependencies
Tool dependencies visible in the file include `llvm-mc`, `llvm-ar`, `FileCheck`, `llvm-objdump`, `not`. Lit feature constraints include `x86`. The test also depends on adjacent `Inputs` fixtures from the Mach-O test directory.

## Integration Points
This test covers the driver/library-search layer and the Mach-O input graph. It verifies that command-line search paths, install names, relative loader tokens, and lazy archive or dylib loading cooperate before symbol resolution begins.

## Risks
Search-path tests are vulnerable to platform path semantics, symlink behavior, duplicate library names, and ordering differences in lazy loading. The large number of RUN lines means a single fixture change can affect several independent assertions in one file.

## Test and Build Signals
The file contains 107 lines and 39 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `ARCHIVESEARCH`, `ARCHIVE`, `DYLIB`, `DYLIBSEARCH`, `FRAMEWORKSEARCH`, `REQUIRES`, `RUN`, `DYLIBSEARCH-NEXT`, `ARCHIVE-NOT`, `ARCHIVESEARCH-NEXT`, `FRAMEWORKSEARCH-NEXT`. It only runs when lit features match `x86`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
