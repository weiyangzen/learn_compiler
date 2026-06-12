# Research: sources/linux/drivers/net/thunderbolt/Makefile

## Purpose
This Makefile builds the Thunderbolt/USB4 networking driver. It maps `CONFIG_USB4_NET` to the `thunderbolt_net` object and links the driver from the implementation and tracepoint source files.

## Important APIs/data structures
The important build variables are `obj-$(CONFIG_USB4_NET) := thunderbolt_net.o`, `thunderbolt_net-objs := main.o trace.o`, and `CFLAGS_trace.o := -I$(src)`.

There are no runtime data structures; the file controls object composition and trace include paths.

## Control flow
Kbuild includes `thunderbolt_net.o` only when `CONFIG_USB4_NET` is enabled. The composite object is linked from `main.o` and `trace.o`. The extra trace CFLAGS ensure `trace.c` can include the local `trace.h` through the tracepoint build mechanism.

## Dependencies
The Makefile depends on `Kconfig` defining `CONFIG_USB4_NET`, and on `main.c`, `trace.c`, and `trace.h` being present in this directory. Tracepoint generation depends on the include path matching `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` in `trace.h`.

## Integration points
The built object registers a Thunderbolt service driver and defines tracepoints. The Makefile integration ensures tracepoints are compiled into the same module as the driver implementation.

## Risks
If `trace.o` is omitted, tracepoint definitions declared in `trace.h` may be unresolved or unavailable. If `CFLAGS_trace.o` is wrong, tracepoint generation can fail to locate `trace.h`. Object naming must stay aligned with the Kconfig help text module name.

## Test/build signals
Build signals include successful `CONFIG_USB4_NET=y` and `m` builds, no tracepoint include failures, and a produced module named `thunderbolt_net` for modular builds. Runtime trace validation should show the `thunderbolt_net` trace events are available when the module is loaded.
