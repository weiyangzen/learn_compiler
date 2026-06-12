# Research: sources/gcc/zlib/old/Makefile.riscos

## Purpose
This RISC OS makefile builds a platform-specific zlib library image `@.lib`, two test applications `@.example` and `@.minigzip`, and an optional install layout rooted at `lib:zlib`. It adapts zlib’s build and smoke-test workflow to Acorn/RISC OS tool names, path syntax, and packaging conventions.

## Important APIs/Data Structures
The main interfaces are RISC OS tool flags (`CCflags`, `Linkflags`, `LibFileflags`), final targets (`@.lib`, `test`, `install`, `clean`), and an extensive dependency table mapping logical object names like `o.deflate` to source and header members. The file’s target naming convention uses RISC OS directory semantics such as `@.o.adler32` and `@.h.zlib`.

## Control Flow
Building `@.lib` compiles the required zlib sources to objects and packages them with `LibFile`. The `test` target first duplicates the library into `@.libc`, then repeatedly compresses and decompresses it with different `minigzip` modes (`-f`, `-h`, `-9`, `-1`) before diffing the result against the original and running `@.example`. `install` creates the destination directories, copies headers and library members, and emits a success message; `clean` removes binaries and object trees.

## Dependencies
This makefile depends on RISC OS build tools such as `cc`, `Link`, `LibFile`, `diff`, `cdir`, `copy`, and `wipe`. It assumes a zlib source organization containing older files like `gzio`, `infblock`, `infcodes`, and `infutil`, which reflects an older zlib codebase shape.

## Integration Points
The file integrates zlib into RISC OS by using native archive and object naming conventions and by providing an `install` target that stages `zlib` and `zconf` headers plus the library into a configurable `libdest`. Its sample applications serve as both runtime validation and examples for consumers on this platform.

## Risks
Because the file targets an older zlib source layout, it is especially susceptible to source drift if used against newer trees. The unusual RISC OS path syntax and toolchain commands make the build hard to validate outside a native or emulated environment. The manual dependency list also creates ongoing maintenance burden if headers or source names change.

## Test/Build Signals
Useful signals are successful creation of `@.lib`, `@.example`, and `@.minigzip`, a clean `diff @.lib @.libc` after repeated recompression cycles, and visible output from `@.example`. The explicit dependency section also acts as a build-maintenance signal, documenting which source/header relationships the port expected at the time.
