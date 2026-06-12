# Research: sources/linux/drivers/xen/xenbus/xenbus_dev_backend.c

## Purpose
`xenbus_dev_backend.c` exposes a privileged miscdevice, `/dev/xen/xenbus_backend`, used by a local xenstored/backend setup process to access the Xenstore shared page and establish the Xenstore event channel in the initial domain.

## Important APIs and Data Structures
- `xenbus_backend_open()` restricts access to `CAP_SYS_ADMIN`.
- `xenbus_alloc()` grants the reserved Xenstore page to a requested domain and allocates an unbound event channel.
- `xenbus_backend_ioctl()` implements `IOCTL_XENBUS_BACKEND_EVTCHN` and `IOCTL_XENBUS_BACKEND_SETUP`.
- `xenbus_backend_mmap()` maps `xen_store_interface` into userspace.
- `xenbus_backend_dev` registers the miscdevice `xen/xenbus_backend`.

## Control Flow
Open and ioctl/mmap paths first enforce `CAP_SYS_ADMIN`. `IOCTL_XENBUS_BACKEND_EVTCHN` returns the current `xen_store_evtchn` if configured. `IOCTL_XENBUS_BACKEND_SETUP` calls `xenbus_alloc(domid)`, which suspends Xenstore activity, refuses setup if xenstored is already ready, grants `GNTTAB_RESERVED_XENSTORE` to the target domain, allocates an unbound event channel, deinitializes old comms if present, sets `xen_store_evtchn`, and resumes Xenstore. `mmap` maps exactly one page at offset zero.

## Dependencies
The file depends on Xen initial-domain checks, Xen grant table APIs, Xen event-channel hypercalls, Xen page helpers, miscdevice registration, Linux capabilities, and Xenbus globals/functions from `xenbus.h`.

## Integration Points
It integrates with Xenstore core state in `xenbus_probe.c` via `xen_store_interface` and `xen_store_evtchn`, and with comms reset in `xenbus_comms.c` via `xb_deinit_comms()`. It is built only with backend support according to the Makefile.

## Risks
This device exposes the Xenstore page and event-channel setup to userspace, so capability checks are critical. `xenbus_alloc()` refuses a second setup after Xenstore is ready because watch restoration depends on communication over the newly created port. Incorrect mmap size or offset is rejected, but privileged misuse can still break Xenstore communication.

## Test and Build Signals
Build requires `CONFIG_XEN_BACKEND`. Runtime signals include device registration only in the initial domain, successful `IOCTL_XENBUS_BACKEND_SETUP` returning a port, successful one-page mmap, `-EEXIST` when xenstored is already running, and `-EPERM` for unprivileged open/ioctl/mmap.
