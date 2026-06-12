# Research: sources/linux/drivers/net/can/usb/kvaser_usb/Makefile

## Purpose
This Makefile defines how the Kvaser USB CAN driver is built as a composite kernel object. It maps `CONFIG_CAN_KVASER_USB` to `kvaser_usb.o` and lists the object files linked into that module.

## Important APIs and Data Structures
The key build variables are `obj-$(CONFIG_CAN_KVASER_USB)` and `kvaser_usb-y`. `obj-*` selects the module/built-in object based on Kconfig state, while `kvaser_usb-y` aggregates `kvaser_usb_core.o`, `kvaser_usb_devlink.o`, `kvaser_usb_leaf.o`, and `kvaser_usb_hydra.o` into one logical driver.

## Control Flow
There is no runtime control flow. During kernel build, Kbuild sees `CONFIG_CAN_KVASER_USB`, schedules `kvaser_usb.o`, and links the four implementation objects into that output. The linked object contains one USB driver registration from the core file and the backend operation tables from the Leaf and Hydra files.

## Dependencies
The file depends on Kbuild conventions and the Kconfig symbol `CONFIG_CAN_KVASER_USB`. Its object list must stay aligned with declarations in `kvaser_usb.h`: core code references devlink operations and the Leaf/Hydra `kvaser_usb_dev_ops` tables, so omitting any object would create unresolved symbols.

## Integration Points
This Makefile is the integration point between the CAN USB Kconfig selection and the split Kvaser implementation. It makes `kvaser_usb_core.c`, `kvaser_usb_devlink.c`, `kvaser_usb_leaf.c`, and `kvaser_usb_hydra.c` part of one module namespace and one `KBUILD_MODNAME`.

## Risks
Because the driver is split across protocol backends, a stale object list can silently exclude a backend or metadata provider at link time. Adding a new backend or moving devlink code requires updating this aggregate list. The file is intentionally tiny, so the main risk is accidental build breakage rather than runtime behavior.

## Test and Build Signals
The primary signal is a kernel or module build with `CONFIG_CAN_KVASER_USB=m` or `y` producing `kvaser_usb.o` without unresolved symbols. A secondary signal is that the resulting module probes both Leaf/UsbcanII and Hydra product IDs, confirming all backend objects were linked.
