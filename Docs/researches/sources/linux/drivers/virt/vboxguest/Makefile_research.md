# Research: sources/linux/drivers/virt/vboxguest/Makefile

## Purpose
Builds the VirtualBox Guest composite driver object.

## Important APIs/Data Structures
`vboxguest-y := vboxguest_linux.o vboxguest_core.o vboxguest_utils.o` defines the composite object parts. `obj-$(CONFIG_VBOXGUEST) += vboxguest.o` emits the driver when enabled.

## Control Flow
Kbuild links the Linux glue, core logic, and utilities into `vboxguest.o` as built-in or module according to `CONFIG_VBOXGUEST`.

## Dependencies
Depends on `CONFIG_VBOXGUEST` and the three source objects named in the composite list, which are outside this work item's research scope.

## Integration Points
Connects the VirtualBox guest driver Kconfig option to its object composition in the virt driver tree.

## Risks
This Makefile references sources not included in the current work item; this report does not analyze those implementations. Any rename or split of the component objects must update `vboxguest-y`.

## Test/Build Signals
Build with `CONFIG_VBOXGUEST=m` should produce `vboxguest.ko` linked from the three component objects.
