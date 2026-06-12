# Research: sources/linux/include/xen/xenbus_dev.h

## Purpose
`xenbus_dev.h` defines ioctl numbers for the `/dev/xen/xenbus_backend` userspace interface.

## Important APIs/data structures
- `IOCTL_XENBUS_BACKEND_EVTCHN` identifies the ioctl used for backend event-channel access/setup.
- `IOCTL_XENBUS_BACKEND_SETUP` identifies the ioctl used to initialize backend XenBus device access.
- Both are encoded with `_IOC(_IOC_NONE, 'B', number, 0)`.

## Control flow
Userspace opens the xenbus backend device and issues these ioctl commands. Kernel device code decodes the command numbers and performs setup or event-channel related actions for backend XenBus operation.

## Dependencies
The header includes `linux/ioctl.h` for `_IOC` and `_IOC_NONE`. It depends on the corresponding xenbus backend character-device implementation to attach semantics to these command numbers.

## Integration points
It connects userspace backend tooling with the kernel XenBus backend device node. The constants are part of the user/kernel ABI for `/dev/xen/xenbus_backend`.

## Risks
Ioctl numbers are ABI and must remain stable. The header carries no argument type information because both commands encode size zero, so implementation and callers must agree out of band on any associated file or event-channel behavior.

## Test/build signals
Build signals include userspace-facing and kernel xenbus backend code compiling with these constants. Runtime signals include successful ioctl return values and usable backend event-channel/setup state.
