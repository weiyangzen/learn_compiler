# Research: sources/linux/include/uapi/xen/evtchn.h

## Purpose
This UAPI header defines the ioctl interface for `/dev/xen/evtchn`, the userspace event-channel device used for Xen notifications.

## Important APIs/Data Structures
Ioctls cover binding VIRQ, interdomain, unbound, static ports, unbinding, notifying, resetting the event buffer, and restricting a file descriptor to one domain. Structs include `ioctl_evtchn_bind_virq`, `ioctl_evtchn_bind_interdomain`, `ioctl_evtchn_bind_unbound_port`, `ioctl_evtchn_unbind`, `ioctl_evtchn_notify`, `ioctl_evtchn_restrict_domid`, and `ioctl_evtchn_bind`.

## Control Flow
Userspace binds event channels, reads delivered ports from the device, writes or ioctls to notify peers, and unbinds ports when finished.

## Dependencies
The ABI depends on Xen public types such as `domid_t` and Linux ioctl encoding.

## Integration Points
It integrates with Xen guests/tools, backend/frontend drivers in userspace, and event notification loops.

## Risks
Domain restriction is one-way per file descriptor and must be enforced for isolation. Port lifecycle races can cause notifications to stale or unbound ports.

## Test/Build Signals
Signals include successful Xen tools compilation, correct bind return ports, poll/read notification behavior, and expected permission failures for restricted domains.
