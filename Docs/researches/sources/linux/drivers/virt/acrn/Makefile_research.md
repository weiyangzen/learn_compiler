# Research: sources/linux/drivers/virt/acrn/Makefile

## Purpose
This Makefile defines the ACRN HSM composite object and its component files.

## Important APIs/Data Structures
`obj-$(CONFIG_ACRN_HSM) := acrn.o` builds the module or built-in object. `acrn-y` lists `hsm.o`, `vm.o`, `mm.o`, `ioreq.o`, `ioeventfd.o`, and `irqfd.o` as linked components.

## Control Flow
kbuild links the listed component objects into `acrn.o` when `CONFIG_ACRN_HSM` is enabled. The component list shows that the visible HSM ioctl layer is linked with VM lifecycle, memory mapping, I/O request, ioeventfd, and irqfd support.

## Dependencies
The file depends on `CONFIG_ACRN_HSM` from the local Kconfig and on the listed component source files existing in the same directory.

## Integration Points
It is reached from `drivers/virt/Makefile` and produces the module described by `hsm.c` metadata.

## Risks
Because all components are linked into one object, missing or broken APIs in any component fail the whole HSM build. The listed subset includes `hsm.o` and `ioeventfd.o`; other linked components are outside this work item but are build dependencies.

## Test/Build Signals
Build validation is successful compilation and link of `acrn.o` for `CONFIG_ACRN_HSM=y` and `m`.
