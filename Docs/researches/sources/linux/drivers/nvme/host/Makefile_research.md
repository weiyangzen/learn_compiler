# Research: sources/linux/drivers/nvme/host/Makefile

## Purpose
The host Makefile maps NVMe host Kconfig symbols to core, PCI, fabrics, RDMA, FC, TCP, and Apple ANS object modules.

## Important APIs/Data Structures
- `nvme-core-y` always includes `core.o ioctl.o sysfs.o pr.o`.
- Optional core pieces include `constants.o`, `trace.o`, `multipath.o`, `zns.o`, `fault_inject.o`, `hwmon.o`, and `auth.o`.
- Transport modules are `nvme.o`, `nvme-fabrics.o`, `nvme-rdma.o`, `nvme-fc.o`, `nvme-tcp.o`, and `nvme-apple.o`.

## Control Flow
There is no runtime control flow. Kbuild includes objects according to `CONFIG_*` symbols selected by host Kconfig.

## Dependencies
It depends on host source files, `CONFIG_NVME_*` symbols, and the local include path through `ccflags-y += -I$(src)`.

## Integration Points
This file determines whether `host/auth.c`, `host/constants.c`, and `host/apple.c` from this work item are compiled into their respective modules.

## Risks
Optional object placement affects exported symbols and module dependencies. For example, verbose-error string helpers only exist when `CONFIG_NVME_VERBOSE_ERRORS` includes `constants.o`, and host auth only exists when `CONFIG_NVME_HOST_AUTH` is enabled.

## Test/Build Signals
Signals include building each host transport as built-in and module, checking `nvme-core` composition under optional configs, and modpost export validation.
