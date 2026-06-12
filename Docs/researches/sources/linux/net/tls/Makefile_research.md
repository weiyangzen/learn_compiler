# Research: sources/linux/net/tls/Makefile

## Purpose

`Makefile` describes how the kernel TLS subsystem is built and which objects are conditional on TLS offload features.

## Important APIs/Data Structures

- `CFLAGS_trace.o := -I$(src)` adds the source directory to trace object compilation, supporting generated trace include paths.
- `obj-$(CONFIG_TLS) += tls.o` builds the aggregate TLS object when TLS is enabled.
- Base TLS objects are `tls_main.o`, `tls_sw.o`, `tls_proc.o`, `trace.o`, and `tls_strp.o`.
- `tls-$(CONFIG_TLS_TOE) += tls_toe.o` adds legacy TOE support.
- `tls-$(CONFIG_TLS_DEVICE) += tls_device.o tls_device_fallback.o` adds hardware offload and fallback support.

## Control Flow

The kernel build system collects base TLS objects into `tls.o` when `CONFIG_TLS` is enabled. Conditional assignment appends TOE or device offload objects according to the boolean feature options from Kconfig.

## Dependencies

The Makefile depends on Kbuild conventions and the configuration symbols from `Kconfig`. The trace include flag supports `trace.c`/trace header generation.

## Integration Points

- `Kconfig` controls which object lists are active.
- `tls.h` declares symbols implemented by the conditionally built files.
- Hardware offload code in `tls_device.c` and fallback code in `tls_device_fallback.c` are compiled as a pair under `CONFIG_TLS_DEVICE`.

## Risks

- Missing a conditional object would leave declarations unresolved when the feature is enabled.
- Adding tracepoints may require maintaining the `CFLAGS_trace.o` include path.
- Device offload fallback must remain compiled with the main device file because `tls_device.c` calls fallback initialization and transmit validation uses fallback entry points.

## Test/Build Signals

- `CONFIG_TLS=m/y` should produce `tls.o` with all base objects.
- `CONFIG_TLS_DEVICE=y` should compile and link `tls_device.o` and `tls_device_fallback.o`.
- `CONFIG_TLS_TOE=y` should add `tls_toe.o`.
