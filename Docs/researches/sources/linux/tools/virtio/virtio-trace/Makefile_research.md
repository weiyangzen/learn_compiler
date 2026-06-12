# Research: sources/linux/tools/virtio/virtio-trace/Makefile

## Purpose
Builds the virtio trace agent userspace utility from its control, read/write, and main source files.

## Important APIs/data structures
Defines object lists and compiler/linker flags for the trace agent binary.

Observed top-level signals: no additional top-level symbols beyond the file role.

## Control flow
Compiles `trace-agent.c`, `trace-agent-ctl.c`, and `trace-agent-rw.c`, linking with pthread support as needed.

## Dependencies
Depends on a C compiler, pthreads, and local `trace-agent.h`.

## Integration points
Entry point for building the tracefs/debugfs raw trace pipe reader used by virtio tracing workflows.

## Risks
Tracefs path and host kernel tracing permissions are runtime constraints outside the build.

## Test/build signals
`make -C sources/linux/tools/virtio/virtio-trace` should produce the trace agent executable.
