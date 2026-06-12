# Research: sources/linux/drivers/xen/xenbus/Makefile

## Purpose
This Makefile defines how the Xenbus core, frontend device node, backend device node, and frontend/backend probe support are compiled into the Linux kernel build.

## Important APIs and Data Structures
- `obj-y += xenbus.o` builds the core Xenbus object from multiple compilation units.
- `xenbus-y` includes `xenbus_client.o`, `xenbus_comms.o`, `xenbus_xs.o`, and `xenbus_probe.o`.
- `xenbus-$(CONFIG_XEN_BACKEND)` conditionally adds backend probing.
- `obj-y += xenbus_dev_frontend.o` always builds the frontend miscdevice when Xenbus is built.
- `obj-$(CONFIG_XEN_BACKEND)` and `obj-$(CONFIG_XEN_XENBUS_FRONTEND)` control backend miscdevice and frontend probe support.

## Control Flow
There is no runtime flow, but build composition determines which initcalls and exported symbols are present. The core `xenbus.o` always contains client APIs, comms, Xenstore operations, and generic probing. Backend support is included when `CONFIG_XEN_BACKEND` is enabled. Frontend probing is controlled separately by `CONFIG_XEN_XENBUS_FRONTEND`.

## Dependencies
The file depends on Kbuild variables and Xen-related kernel configuration symbols. It names `xenbus_xs.o`, which is outside the listed source set but part of the same linked core object.

## Integration Points
The Makefile ties together `xenbus_client.c`, `xenbus_comms.c`, `xenbus_probe.c`, `xenbus_probe_backend.c`, `xenbus_dev_frontend.c`, `xenbus_dev_backend.c`, and `xenbus_probe_frontend.c`. Those objects provide exported APIs consumed by Xen frontend/backend drivers such as xen-pciback and xen-scsiback.

## Risks
Configuration mismatches change available runtime surfaces. For example, backend drivers requiring `xenbus_register_backend()` need `CONFIG_XEN_BACKEND`, while frontend bus enumeration depends on `CONFIG_XEN_XENBUS_FRONTEND`. Since `xenbus_dev_frontend.o` is unconditional within this directory, its init path still gates itself with `xen_domain()`.

## Test and Build Signals
Build verification should check linked membership of `xenbus.o` under the selected config and confirm expected initcalls appear: core Xenbus postcore/device init, backend bus init when backend is enabled, backend miscdevice when backend is enabled, and frontend bus init when frontend support is enabled.
