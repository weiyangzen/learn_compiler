# Research: sources/linux/tools/iio/Makefile

## Purpose

`Makefile` builds and installs Industrial I/O userspace tools: `iio_event_monitor`, `lsiio`, and `iio_generic_buffer`.

## Important APIs and Data Structures

- `ALL_TARGETS` lists the three programs.
- `$(OUTPUT)include/linux/iio` prepares symlinks to UAPI `buffer.h`, `events.h`, and `types.h`.
- `IIO_UTILS_IN` is the shared utility object used by all three tools.
- Per-tool intermediate objects are built through the tools build framework and linked into final programs.

## Control Flow

The build resolves `srctree`, disables built-in rules, imports tools build support, prepares generated UAPI include symlinks, builds `iio_utils` and each program object, links final executables, and supports clean/install.

## Dependencies

The file depends on the kernel IIO UAPI headers, `../scripts/Makefile.include`, `tools/build/Makefile.include`, and a C compiler.

## Integration Points

It connects the IIO sample tools to sysfs/chardev UAPI headers and the kernel tools installation convention under `$(bindir)`.

## Risks

The symlink target is a directory-like path whose rule creates multiple header symlinks; stale output trees can hide missing UAPI updates. All tools depend on `iio_utils`, so utility ABI changes affect the whole directory.

## Test and Build Signals

A successful build creates all three executables and generated `include/linux/iio` header links. Runtime testing needs IIO devices under `/sys/bus/iio/devices` and `/dev/iio:device*`.
