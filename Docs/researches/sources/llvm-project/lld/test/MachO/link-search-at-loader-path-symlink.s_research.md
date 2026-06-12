# Research: sources/llvm-project/lld/test/MachO/link-search-at-loader-path-symlink.s

## Purpose
This file is a Mach-O lld lit test for @loader_path resolution when the loading dylib is reached through symlinked paths. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The core APIs under test are ld64-compatible search options such as `-l`, `-L`, `-F`, `@rpath`, `@loader_path`, and `@executable_path`. Representative symbols: `_foo`, `_bar`, `_main`.

## Control Flow
The test begins by splitting embedded fixtures into a temporary directory, keeping object, archive, dylib, and text-list inputs deterministic. Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. FileCheck prefixes drive separate assertions: `REQUIRES`, `UNSUPPORTED`, `RUN`.

## Dependencies
Tool dependencies visible in the file include `not`, `split-file`, `llvm-mc`. Lit feature constraints include `x86`, `system-windows`. Embedded split-file fixtures include `foo.s`, `bar.s`, `test.s`.

## Integration Points
This test covers the driver/library-search layer and the Mach-O input graph. It verifies that command-line search paths, install names, relative loader tokens, and lazy archive or dylib loading cooperate before symbol resolution begins.

## Risks
Search-path tests are vulnerable to platform path semantics, symlink behavior, duplicate library names, and ordering differences in lazy loading. The file explicitly excludes or constrains Windows behavior, which signals path or filesystem assumptions.

## Test and Build Signals
The file contains 59 lines and 21 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `REQUIRES`, `UNSUPPORTED`, `RUN`. It only runs when lit features match `x86`, `system-windows`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
