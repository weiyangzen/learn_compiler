# Research: sources/linux/tools/counter/Makefile

## Purpose
This Makefile builds and installs the Linux counter subsystem sample tools `counter_example` and `counter_watch_events`.

## Important APIs/Data Structures
Key variables are `ALL_TARGETS`, `ALL_PROGRAMS`, `CFLAGS`, `OUTPUT`, and `bindir`. The `prepare` target creates an output include symlink for `linux/counter.h` from the kernel UAPI header.

## Control Flow
`all` builds both programs through the kernel tools build system. Each object target depends on `prepare`, invokes `$(MAKE) $(build)=...`, and links the resulting object into an executable. `install` copies programs into `$(DESTDIR)$(bindir)`. `clean` removes programs, generated include symlinks, object files, and dependency metadata.

## Dependencies
It depends on `../scripts/Makefile.include`, the tools build system, a C compiler, and the kernel UAPI counter header.

## Integration Points
The Makefile lets sample counter applications build in-tree or with an alternate `OUTPUT` while still using the kernel's UAPI header.

## Risks
The generated symlink must be refreshed if the UAPI header path changes. `OUTPUT` handling affects cleanup and install paths. The build assumes tools build infrastructure is available relative to this directory.

## Test/Build Signals
`make -C tools/counter` should produce both executables. `make install` should install them, and `make clean` should remove generated artifacts.
