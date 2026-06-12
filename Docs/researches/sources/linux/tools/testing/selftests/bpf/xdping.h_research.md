# Research: sources/linux/tools/testing/selftests/bpf/xdping.h

## Purpose
This header defines constants and shared telemetry layout for the XDP ping test.

## Important APIs/data structures
- `XDPING_MAX_COUNT` bounds the number of ping exchanges.
- `XDPING_DEFAULT_COUNT` provides the default run count.
- `struct pinginfo` contains the fields shared between BPF and userspace for sequence/count/state/timing data.

## Control flow
There is no local control flow. BPF code updates `struct pinginfo` in a map, and `xdping.c` reads and formats those fields for userspace output.

## Dependencies
The header depends on fixed-width kernel/UAPI integer types being available to both C compilation contexts.

## Integration points
It is the ABI between the XDP ping userspace driver and its BPF program. Field order and sizes must match for map value interpretation.

## Risks
- Changing `struct pinginfo` without regenerating or updating both sides breaks map compatibility.
- Count constants should stay consistent with userspace argument validation.

## Test/build signals
Build signal is successful inclusion by XDP ping source files. Runtime signal is sane stats output from `xdping.c` rather than corrupted map values.
