# Research: sources/linux/tools/dma/Makefile

## Purpose

`Makefile` builds and installs the `dma_map_benchmark` userspace tool from the kernel tools tree or from a selftests-style out-of-tree build.

## Important APIs and Data Structures

- `ALL_TARGETS := dma_map_benchmark` defines the single program produced by this directory.
- `CFLAGS` adds optimization, warnings, debug info, `_GNU_SOURCE`, and `-I$(OUTPUT)include` so generated UAPI links are found.
- `$(OUTPUT)include/linux/map_benchmark.h` is a symlink to `../../include/uapi/linux/map_benchmark.h`.
- `prepare` creates the generated include tree before compiling.

## Control Flow

The build resolves `srctree` when it is not supplied, disables built-in make rules, imports `tools/build/Makefile.include`, creates the UAPI header symlink, then compiles `dma_map_benchmark.c` directly with `$(CC)`. `install` copies built programs into `$(DESTDIR)$(bindir)`, and `clean` removes binaries, generated headers, objects, dependency files, and command files.

## Dependencies

The file depends on `../scripts/Makefile.include`, `$(srctree)/tools/build/Makefile.include`, a working C compiler, and the UAPI header `include/uapi/linux/map_benchmark.h` from the kernel source tree.

## Integration Points

It integrates the standalone tool with the broader kernel `tools/` build conventions and exposes the generated Linux UAPI include path consumed by `dma_map_benchmark.c`.

## Risks

Incorrect `srctree` or `OUTPUT` handling can point the UAPI symlink at the wrong kernel tree. The compile rule emits the binary as `dma_map_benchmark` rather than `$(OUTPUT)dma_map_benchmark`, so out-of-tree behavior depends on the surrounding tools build variables and invocation model.

## Test and Build Signals

A successful `make -C sources/linux/tools/dma` should create `dma_map_benchmark` and `$(OUTPUT)include/linux/map_benchmark.h`. `make clean` should remove the binary and generated include directory. Runtime testing requires debugfs support for `/sys/kernel/debug/dma_map_benchmark`.
