# Research: sources/linux/net/kcm/Makefile

## Purpose
Builds the KCM socket module/object.

## Important APIs/Data Structures
- `obj-$(CONFIG_AF_KCM) += kcm.o` enables the aggregate KCM object.
- `kcm-y := kcmsock.o kcmproc.o` composes the object from socket implementation and procfs reporting files.

## Control Flow
There is no runtime control flow. Kbuild links `kcmsock.o` and `kcmproc.o` into `kcm.o` when `CONFIG_AF_KCM` is selected.

## Dependencies
Depends on `CONFIG_AF_KCM` from Kconfig. `kcmsock.o` provides the protocol/module lifecycle, while `kcmproc.o` contributes procfs helpers compiled into the same object.

## Integration Points
Connects the KCM Kconfig symbol to the two source files in this subset.

## Risks
Both files are part of one module, so unresolved references between proc and socket code surface at link time. Procfs stubs in `kcmproc.c` must remain compatible with module init/exit calls from `kcmsock.c` when procfs is disabled.

## Test/Build Signals
Build signal is `CONFIG_AF_KCM=m` or `CONFIG_AF_KCM=y`, including configurations with and without procfs.
