# Research: sources/linux/tools/testing/selftests/mm/check_config.sh

## Purpose
This build helper probes for liburing support and generates local configuration files consumed by the mm Makefile and C tests.

## Important APIs/Data Structures
It writes `local_config.h` and `local_config.mk`, creates temporary C/object paths from `mktemp`, and attempts to compile a file including `<liburing.h>` using `$CC $CFLAGS`.

## Control Flow
The script creates a small C source, compiles it, then checks whether the object file exists. On success, it writes `#define LOCAL_CONFIG_HAVE_LIBURING 1` and `IOURING_EXTRA_LIBS = -luring`; on failure, it writes comments/no extra libs. It removes temporary files at the end.

## Dependencies
It depends on environment variables `CC` and `CFLAGS`, a compiler, optional liburing headers, shell redirection, and `mktemp`.

## Integration Points
The mm Makefile declares `local_config.mk local_config.h: check_config.sh` and includes the generated Makefile fragment. `cow.c` includes `local_config.h` to enable optional io_uring COW tests.

## Risks
The script does not use `set -e`, so compiler diagnostics are tolerated as feature detection. Temporary cleanup uses `rm ${tmpname}.*`, which assumes only its generated files match. A compile warning policy embedded in `CFLAGS` could turn warnings into detection failure.

## Test/Build Signals
Generated `local_config.h` either defines `LOCAL_CONFIG_HAVE_LIBURING` or records no support. The Makefile emits a missing-liburing warning when `IOURING_EXTRA_LIBS` is empty.
