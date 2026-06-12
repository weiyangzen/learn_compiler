# Research: sources/linux/tools/power/x86/turbostat/Makefile

## Purpose

The `turbostat/Makefile` builds, installs, cleans, and snapshots the `turbostat` power-analysis utility. It supports normal in-tree builds, alternate build output via `O=`, installation under `PREFIX`/`DESTDIR`, and creating a dated standalone source tarball.

## Important APIs and Data Structures

- Build variables: `CC`, `BUILD_OUTPUT`, `PREFIX`, `DESTDIR`, `DAY`, and `SNAPSHOT`.
- `BUILD_OUTPUT` defaults to `$(CURDIR)` and is overridden when `O=` is supplied on the command line.
- `override CFLAGS +=` appends optimization, warning, include, header-path macro, large-file, and fortify flags.
- The pattern rule `%: %.c` compiles a C file into `$(BUILD_OUTPUT)/$@` and links with `-lcap -lrt`.
- Phony targets include `clean`, `install`, and `snapshot`.

## Control Flow

The default target `turbostat` depends on `turbostat.c`; the pattern rule creates the output directory and invokes the compiler. `clean` removes the built binary and current dated snapshot tarball. `install` builds `turbostat`, installs the binary into `$(DESTDIR)$(PREFIX)/bin`, and installs the man page into `share/man/man8`.

The `snapshot` target builds `turbostat`, creates a `turbostat-YYYY.MM.DD` directory, copies source/man/build files plus `intel-family.h`, rewrites `msr-index.h` to use a local `bits.h`, generates local `bits.h` and `build_bug.h` compatibility headers, writes a snapshot-local Makefile with local header macro paths, removes header-macro lines from the original Makefile content, and packages the directory as `turbostat-YYYY.MM.DD.tar.gz`.

## Dependencies

Build dependencies include `gcc` or `$(CROSS_COMPILE)gcc`, `turbostat.c`, Linux headers reached through relative paths, libcap, librt, shell utilities (`mkdir`, `rm`, `install`, `cp`, `sed`, `echo`, `tar`), and the man page `turbostat.8`.

## Integration Points

The Makefile integrates `turbostat.c` with Linux kernel header definitions by passing macro paths for `MSRHEADER`, `INTEL_FAMILY_HEADER`, and `BUILD_BUG_HEADER`. The snapshot target decouples those dependencies by copying and generating local headers suitable for a standalone tarball.

## Risks

- Relative header paths assume the Makefile remains in the kernel tools tree layout.
- Link dependencies on `-lcap -lrt` must be available on the build host.
- `O=` changes only output placement; source-relative header paths are still evaluated from this directory.
- Snapshot naming uses the current date, so repeated snapshots on the same day overwrite the tarball and directory.
- Generated compatibility headers are minimal and may need updates if `turbostat.c` starts using more kernel helper macros.

## Test and Build Signals

Primary signals are `make`, `make O=<dir>`, `make clean`, `make install DESTDIR=<staging>`, and `make snapshot`. A successful build produces `turbostat` in `BUILD_OUTPUT`; a successful snapshot produces `turbostat-YYYY.MM.DD.tar.gz` containing local compatibility headers and a rewritten Makefile.
