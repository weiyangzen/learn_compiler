# Research: sources/linux/tools/mm/Makefile

## Purpose
This Makefile builds and installs the user-space memory-management tools in `tools/mm`: `page-types`, `slabinfo`, `page_owner_sort`, and `thp_swap_allocator_test`, plus installation of `thpmaps`.

## Important APIs/Data Structures
The main variables are `BUILD_TARGETS`, `INSTALL_TARGETS`, `LIB_DIR`, `LIBS`, `CFLAGS`, `LDFLAGS`, and `sbindir`. Pattern rule `%: %.c` compiles each C tool and links it with `../lib/api/libapi.a` and pthread support.

## Control Flow
The default `all` target builds all tools, each tool depends on `$(LIBS)`, and `$(LIBS)` delegates to `make -C ../lib/api`. `clean` removes local binaries and cleans the API library. `install` builds tools, creates `$(DESTDIR)$(sbindir)`, and installs executable targets.

## Dependencies
It includes `../scripts/Makefile.include`, uses the host C compiler, and depends on the tools API static library. The C flags include `-Wall -Wextra -I../lib/ -pthread`; link flags include `libapi.a` and pthread.

## Integration Points
This Makefile integrates these utilities with the broader kernel tools build conventions and installation layout. It is the build entry point for `page-types.c`, `slabinfo.c`, `page_owner_sort.c`, and `thp_swap_allocator_test.c`.

## Risks
The generic `%: %.c` rule means new C files can become buildable by convention, but only listed `BUILD_TARGETS` are built by default. `INSTALL_TARGETS` includes `thpmaps`, which is not built here, so install expects that script/file to already exist.

## Test/Build Signals
`make -C sources/linux/tools/mm` should produce the four binaries. `make clean` should remove them and clean `../lib/api`; `make install DESTDIR=...` should place tools under `usr/sbin` by default.
