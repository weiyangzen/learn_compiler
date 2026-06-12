# Research: sources/linux/samples/rpmsg/Makefile

## Purpose
Include the RPMsg sample client in the kernel build when its sample config is enabled.

## Important APIs/Data Structures
The Makefile maps `CONFIG_SAMPLE_RPMSG_CLIENT` to `rpmsg_client_sample.o`.

## Control Flow
Kbuild expands the conditional object assignment and compiles the source as built-in or module depending on the config value.

## Dependencies
Requires a Kconfig symbol for `CONFIG_SAMPLE_RPMSG_CLIENT` and the RPMsg framework dependencies selected elsewhere.

## Integration Points
Connects `rpmsg_client_sample.c` to the samples build directory.

## Risks
The Makefile does not enforce runtime remote-processor availability; it only controls compilation.

## Test/Build Signals
Build success is the creation of `rpmsg_client_sample.o` or the corresponding module.
