# Research: sources/linux/tools/lib/api/Makefile

## Purpose
This makefile builds and installs the tools `libapi` static archive and its public headers. It is part of the Linux tools build system and packages common helper APIs for filesystem discovery, debug printing, CPU helpers, I/O, and fd arrays.

## Important APIs/Data Structures
- Main artifact: `$(OUTPUT)libapi.a` built from `$(OUTPUT)libapi-in.o`.
- Build-system variables: `srctree`, `OUTPUT`, `CC`, `AR`, `LD`, `CFLAGS`, `DESTDIR`, `prefix`, `libdir`, `LP64`, `WERROR`, and `DEBUG`.
- Header install sets: `HDRS`, `FD_HDRS`, and `FS_HDRS`, installed under `$(prefix)/include/api`.
- Targets: `all`, `install_lib`, `install_headers`, `install`, `clean`, and `FORCE`.

## Control Flow
1. Include shared scripts from `tools/scripts` and infer `srctree` when not supplied.
2. Configure compiler, archiver, flags, include paths, output paths, and libdir selection.
3. Include `tools/build/Makefile.include` and `tools/scripts/Makefile.include` for fixdep and quiet command helpers.
4. Build `libapi-in.o` by invoking the tools build system with `$(build)=libapi`.
5. Archive `libapi-in.o` into `libapi.a`, install library/headers when requested, and clean generated objects.

## Dependencies
- Linux tools build infrastructure: `tools/build/Makefile.include`, `tools/scripts/Makefile.include`, and `tools/scripts/utilities.mak`.
- A POSIX shell environment with `install`, `rm`, `find`, `xargs`, compiler, and archiver.
- Source include directories `tools/lib/api` and `tools/include`.

## Integration Points
- Consumed by tools such as perf and other Linux tools needing reusable API helpers.
- Header install layout exposes `api/cpu.h`, `api/debug.h`, `api/io.h`, `api/io_dir.h`, `api/fd/array.h`, `api/fs/fs.h`, and `api/fs/tracing_path.h`.
- Obeys `OUTPUT` and `DESTDIR` so it can participate in out-of-tree builds and package staging.

## Risks
- `find ... | xargs $(RM)` in `clean` can invoke `rm` with no inputs depending on platform behavior.
- `DEBUG=0` adds both `-O3` and `_FORTIFY_SOURCE`; nonzero or unset debug builds remain unoptimized but still warning-heavy.
- `WERROR` defaults to treating warnings as errors unless explicitly set to zero, which can break builds with newer compilers.
- Install helper quoting is custom and depends on make/shell expansion being correct for unusual paths.

## Test/Build Signals
- `make -C tools/lib/api` should produce `libapi.a`.
- `make install_headers` should populate the include/api hierarchy.
- `make clean` should remove archive and object/cmd/dependency files under `OUTPUT` or the current directory.
