# Research: sources/linux/drivers/net/can/kvaser_pciefd/Makefile

## Purpose
This Makefile defines the Kbuild object composition for the Kvaser PCIe FD CAN driver. It maps the `CONFIG_CAN_KVASER_PCIEFD` option to a composite `kvaser_pciefd` object built from core and devlink implementation files.

## Important APIs/Data Structures
- `obj-$(CONFIG_CAN_KVASER_PCIEFD) += kvaser_pciefd.o` enables the composite driver object when the Kconfig symbol is enabled.
- `kvaser_pciefd-y = kvaser_pciefd_core.o kvaser_pciefd_devlink.o` declares the component objects that are linked into `kvaser_pciefd.o`.

## Control Flow
Kbuild expands `CONFIG_CAN_KVASER_PCIEFD`. If it is `y`, the composite object is linked built-in; if `m`, it becomes a module; if disabled, neither component object is built for this driver. The `kvaser_pciefd-y` line then instructs Kbuild to compile/link both implementation objects into the final driver object.

## Dependencies
- Depends on a Kconfig symbol `CONFIG_CAN_KVASER_PCIEFD` defined elsewhere in the CAN driver tree.
- Depends on sibling sources `kvaser_pciefd_core.c` and `kvaser_pciefd_devlink.c`, which are not part of this work item but are required by this Makefile.
- Depends on shared declarations in `kvaser_pciefd.h`.

## Integration Points
- The composite object likely contains PCI probe/core CAN-channel handling plus devlink port support split across the two component files.
- The Makefile is the build-time bridge between the Kvaser PCIe FD Kconfig option and the implementation files that include `kvaser_pciefd.h`.

## Risks
- This file references implementation files outside the assigned research set; build failures would occur if those files are absent or renamed.
- Adding optional features later may require `kvaser_pciefd-$(CONFIG_...)` conditional components rather than the unconditional two-object composition here.

## Test/Build Signals
- With `CONFIG_CAN_KVASER_PCIEFD=m`, Kbuild should produce `kvaser_pciefd.ko` linked from `kvaser_pciefd_core.o` and `kvaser_pciefd_devlink.o`.
- With `CONFIG_CAN_KVASER_PCIEFD=y`, the composite object should link into the kernel's built-in CAN driver objects.
- A local build failure mentioning unresolved symbols between core/devlink pieces would indicate this composite contract is broken.
