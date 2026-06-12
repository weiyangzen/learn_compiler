# Research: sources/linux/net/kcm/Kconfig

## Purpose
Defines the KCM socket protocol configuration option.

## Important APIs/Data Structures
- `CONFIG_AF_KCM` is a tristate option named "KCM sockets".
- It depends on `INET`.
- It selects `BPF_SYSCALL` and `STREAM_PARSER`.

## Control Flow
There is no runtime control flow. Kconfig selection ensures required infrastructure is built when KCM sockets are enabled.

## Dependencies
Requires INET sockets and automatically pulls in BPF syscall support and stream parser support, both required by `kcmsock.c`.

## Integration Points
Feeds `sources/linux/net/kcm/Makefile`, which builds the composite `kcm` object from `kcmsock.o` and `kcmproc.o`.

## Risks
Selecting BPF and stream parser broadens the build/runtime surface for a socket protocol option. If dependencies drift in the implementation without Kconfig updates, KCM may fail to compile in minimal configurations.

## Test/Build Signals
Build signals are `CONFIG_AF_KCM=m/y` with INET enabled and negative coverage when INET is disabled.
