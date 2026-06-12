# Research: sources/linux/drivers/infiniband/hw/qedr/Makefile

## Purpose
This Makefile connects the `INFINIBAND_QEDR` Kconfig symbol to the qedr driver objects and defines the object list linked into `qedr.o`.

## Important APIs/Data Structures
- `obj-$(CONFIG_INFINIBAND_QEDR) := qedr.o` builds the provider only when the Kconfig symbol is enabled.
- `qedr-y := main.o verbs.o qedr_roce_cm.o qedr_iw_cm.o` links the registration/lifecycle file, the general verbs implementation, RoCE GSI/CM support, and iWARP CM support into the driver.

## Control Flow
There is no runtime control flow. Kbuild evaluates `CONFIG_INFINIBAND_QEDR` and, when enabled, compiles the four listed object files into the qedr module or built-in object.

## Dependencies
- Depends on the Kconfig symbol and on all four source files compiling against RDMA core, QED, PCI, netdevice, RoCE, and iWARP headers.
- The object list assumes `verbs.o` exists alongside the listed files; several listed files call functions declared in `verbs.h` and implemented there.

## Integration Points
- Ties `Kconfig` selection to the source files covered by this group plus the unlisted general `verbs.c`/`verbs.h` pair.
- `main.o` supplies module init/exit and QEDE registration; `qedr_roce_cm.o` and `qedr_iw_cm.o` supply protocol-specific connection-manager paths.

## Risks
- Adding a source file without updating `qedr-y` will create unresolved symbols or missing functionality.
- Removing an object here can silently drop protocol support even though headers still declare functions.
- Since RoCE and iWARP CM files are always linked when qedr is enabled, build dependencies must cover both protocol paths.

## Test/Build Signals
- Build with `CONFIG_INFINIBAND_QEDR=m` and confirm `main.o`, `verbs.o`, `qedr_roce_cm.o`, and `qedr_iw_cm.o` are compiled and linked into `qedr.ko`.
- Build with `CONFIG_INFINIBAND_QEDR=n` and confirm no qedr objects are built.
- Link success validates cross-object references among main, verbs, RoCE CM, and iWARP CM code.
