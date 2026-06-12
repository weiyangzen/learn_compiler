# Research: sources/linux/drivers/misc/vmw_vmci/Makefile

## Purpose
This Makefile defines the object composition for the VMware VMCI driver.

## Important APIs/Data Structures
The top-level rule is `obj-$(CONFIG_VMWARE_VMCI) += vmw_vmci.o`. The composite object `vmw_vmci-y` is built from context, datagram, doorbell, driver, event, guest, handle-array, host, queue-pair, resource, and route objects.

## Control Flow
There is no runtime control flow. Kbuild links the listed component objects into `vmw_vmci.o` when `CONFIG_VMWARE_VMCI` is enabled.

## Dependencies
The Makefile depends on the Kconfig symbol `CONFIG_VMWARE_VMCI`. Source-level dependencies are spread across the listed VMCI implementation files, which are outside this work item's allowed source subset.

## Integration Points
This build recipe produces the VMCI module/built-in object that provides VMCI services to other VMware components, including doorbell APIs used by `vmw_balloon.c`.

## Risks
Because VMCI is a composite object, omitting any listed component can cause missing internal symbols or incomplete protocol support. Adding a new VMCI subsystem requires updating this Makefile and ensuring ordering does not hide unresolved dependencies.

## Test/Build Signals
Build validation should confirm that `CONFIG_VMWARE_VMCI=n` omits the object, while `=m` or `=y` compiles and links all eleven component objects into `vmw_vmci.o` without unresolved symbols.
