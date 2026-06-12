# Research: sources/linux/tools/spi/Makefile

## Purpose

The SPI tools Makefile builds and installs the `spidev_test` and `spidev_fdx` userspace utilities against copied/symlinked UAPI SPI headers.

## Important APIs/Data Structures

`ALL_TARGETS` lists `spidev_test` and `spidev_fdx`; `ALL_PROGRAMS` prefixes them with `OUTPUT`. `prepare` creates `$(OUTPUT)include/linux/spi` links to UAPI `spidev.h` and `spi.h`. Per-program intermediate objects are `spidev_test-in.o` and `spidev_fdx-in.o` built through `tools/build/Makefile.include`. `clean` removes binaries, generated include links, objects, dependency files, and command files. `install` copies programs to `$(DESTDIR)$(bindir)`.

## Control Flow

The Makefile includes common tools build settings, derives `srctree` if needed, disables built-in make rules, sets CFLAGS, and defines `all` to build both programs. Each program depends on `prepare`, then links its intermediate object into a binary.

## Dependencies

It depends on `../scripts/Makefile.include`, `tools/build/Makefile.include`, a C compiler/linker, and kernel UAPI SPI headers under `include/uapi/linux/spi`. It uses `mkdir`, `ln`, `rm`, `find`, and `install`.

## Integration Points

This Makefile connects standalone tools builds to the kernel source tree UAPI headers. It exports `srctree`, `OUTPUT`, `CC`, `LD`, and `CFLAGS` for the tools build framework.

## Risks

Header symlink creation assumes source-tree relative paths and may be fragile outside the kernel tree. `clean` recursively deletes generated include content under `OUTPUT`. Install defaults to `/usr/bin`, so packaging should set `DESTDIR` and possibly `bindir`.

## Test/Build Signals

`make -C tools/spi` should produce both binaries. `make clean` should remove generated outputs. `make install DESTDIR=...` validates install paths without touching the host root.
