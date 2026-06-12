# Research: sources/llvm-project/lld/test/MachO/link-search-at-loader-path.s

## Purpose
This file is a Mach-O lld lit test for @loader_path resolution relative to the file that contains the load command. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The core APIs under test are ld64-compatible search options such as `-l`, `-L`, `-F`, `@rpath`, `@loader_path`, and `@executable_path`. Representative symbols: `_foo`, `_bar`, `__TEXT`, `__text`, `_main`. Representative sections or Mach-O names: `__TEXT`, `__text`.

## Control Flow
The test begins by splitting embedded fixtures into a temporary directory, keeping object, archive, dylib, and text-list inputs deterministic. Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. FileCheck prefixes drive separate assertions: `REQUIRES`, `RUN`.

## Dependencies
Tool dependencies visible in the file include `split-file`, `llvm-mc`, `not`. Lit feature constraints include `x86`. Embedded split-file fixtures include `foo.s`, `bar.s`, `main.s`.

## Integration Points
This test covers the driver/library-search layer and the Mach-O input graph. It verifies that command-line search paths, install names, relative loader tokens, and lazy archive or dylib loading cooperate before symbol resolution begins.

## Risks
Search-path tests are vulnerable to platform path semantics, symlink behavior, duplicate library names, and ordering differences in lazy loading.

## Test and Build Signals
The file contains 34 lines and 9 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `REQUIRES`, `RUN`. It only runs when lit features match `x86`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
