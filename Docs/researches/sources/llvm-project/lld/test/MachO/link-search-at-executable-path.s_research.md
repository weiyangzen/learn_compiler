# Research: sources/llvm-project/lld/test/MachO/link-search-at-executable-path.s

## Purpose
This file is a Mach-O lld lit test for runtime dylib path resolution using @executable_path in install names and load commands. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The core APIs under test are ld64-compatible search options such as `-l`, `-L`, `-F`, `@rpath`, `@loader_path`, and `@executable_path`. Representative symbols: `_foo`, `_bar`, `__TEXT`, `__text`, `_main`. Representative sections or Mach-O names: `__TEXT`, `__text`.

## Control Flow
The test begins by splitting embedded fixtures into a temporary directory, keeping object, archive, dylib, and text-list inputs deterministic. Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. Negative invocations are wrapped in `not` and pipe stderr to `FileCheck` so the expected failure mode is part of the contract. FileCheck prefixes drive separate assertions: `ERR`, `REQUIRES`, `RUN`.

## Dependencies
Tool dependencies visible in the file include `split-file`, `llvm-mc`, `not`, `FileCheck`. Lit feature constraints include `x86`. Embedded split-file fixtures include `foo.s`, `bar.s`, `main.s`.

## Integration Points
This test covers the driver/library-search layer and the Mach-O input graph. It verifies that command-line search paths, install names, relative loader tokens, and lazy archive or dylib loading cooperate before symbol resolution begins.

## Risks
Search-path tests are vulnerable to platform path semantics, symlink behavior, duplicate library names, and ordering differences in lazy loading.

## Test and Build Signals
The file contains 41 lines and 10 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `ERR`, `REQUIRES`, `RUN`. It only runs when lit features match `x86`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
