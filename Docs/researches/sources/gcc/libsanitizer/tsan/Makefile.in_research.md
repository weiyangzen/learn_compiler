# Research: sources/gcc/libsanitizer/tsan/Makefile.in

## Purpose
Provides the generated Automake build script that actually drives `make` for the TSan runtime after configure-time substitution.

## Important APIs/Data Structures
- Generated metadata: configure substitutions, tool variables, install paths, dependency tracking rules, libtool link commands.
- Materialized target lists such as `am__objects_1`, `libtsan_la_OBJECTS`, `SOURCES`, and installed directories.
- Expanded build commands: `CXXCOMPILE`, `libtsan_la_LINK`, `LTCPPASCOMPILE`, and install/uninstall helpers.

## Control Flow
`configure` fills in the `@...@` variables and `make` executes the resulting rules. The file translates the higher-level declarations from `Makefile.am` into concrete object lists, compiler invocations, library link steps, dependency generation, and installation recipes.

## Dependencies
Depends on Automake 1.15.1 generation, libtool, shell utilities, and all configure substitutions from the enclosing project.

## Integration Points
Sits directly between the GCC/libsanitizer configure system and the actual TSan build. It captures the resolved list of sources and toolchain commands that package maintainers or build bots will execute.

## Risks
Because it is generated, editing it manually is fragile; changes should generally flow from `Makefile.am` or configure machinery. Mismatches between `Makefile.am` and regenerated `Makefile.in` can hide stale build logic in repositories that do not rerun autotools automatically.

## Test/Build Signals
Successful `make` and object/library generation are the immediate signals. The top comments explicitly identify the file as generated, so source-of-truth checks should compare it against `Makefile.am` and Automake output rather than hand-maintained expectations.
