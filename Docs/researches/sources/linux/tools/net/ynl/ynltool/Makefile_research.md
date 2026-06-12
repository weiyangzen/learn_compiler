# Research: sources/linux/tools/net/ynl/ynltool/Makefile

## Purpose

This Makefile builds and installs the `ynltool` command-line utility.

## Important APIs and Data Structures

Key variables are `SRC_VERSION`, `SRCS`, `OBJS`, `YNLTOOL`, `CFLAGS`, `OUTPUT`, and `bindir`. `CFLAGS` enable warnings as errors, optimization, generated/lib include paths, UAPI include paths, and a `SRC_VERSION` define.

## Control Flow

The default `all` target builds `$(OUTPUT)ynltool`. Source files are compiled to `$(OUTPUT)%.o` with dependency generation. The final binary links all objects with `../libynl.a` and `-lm`. The library target descends into the parent YNL directory. `install` copies the binary to `$(DESTDIR)$(bindir)`.

## Dependencies

It depends on `../Makefile.deps`, GCC, generated YNL headers, libynl, UAPI headers, math library, and a kernel `make kernelversion` call used to derive `SRC_VERSION`.

## Integration Points

It builds `main.c`, `json_writer.c`, `page-pool.c`, and `qstats.c` into one CLI, linking generated netdev bindings through `../libynl.a`.

## Risks

`-Werror` can make compiler-version warnings build-breaking. `OUTPUT` handling requires directories to exist or be valid. Version detection falls back to `unknown` if the kernelversion command fails.

## Test and Build Signals

Good signals are successful object compilation, final `LINK ynltool`, working `ynltool version`, and successful install into the selected bindir.
