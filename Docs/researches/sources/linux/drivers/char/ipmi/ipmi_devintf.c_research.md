# Research: sources/linux/drivers/char/ipmi/ipmi_devintf.c

## Purpose
Implements `/dev/ipmi<N>`: the userspace character-device interface to the OpenIPMI message handler. It manages per-open IPMI users, queues inbound messages, supports a large ioctl ABI set, and creates a device node for each registered SMI interface.

## Important APIs/Data Structures
- `struct ipmi_file_private`: per-open user state including `ipmi_user`, receive queue, async notification, wait queue, mutex, and default timing parameters.
- Receive path: `file_receive_handler()`, `handle_recv()`, `copyout_recv()`.
- Send path: `handle_send_req()` wraps userspace `ipmi_req` into `kernel_ipmi_msg` and calls `ipmi_request_settime()`.
- ioctl dispatchers: `ipmi_ioctl()` and `compat_ipmi_ioctl()`.
- Registration side: `ipmi_new_smi()`, `ipmi_smi_gone()`, `struct ipmi_smi_watcher smi_watcher`.

## Control Flow
- Module init registers the `ipmi` class, allocates/claims a major number, and registers an SMI watcher. Each discovered interface creates `/dev/ipmi<if_num>`.
- `open` allocates `ipmi_file_private`, calls `ipmi_create_user()`, and initializes receive queueing.
- Incoming IPMI messages are queued by `file_receive_handler()`; `poll`, `fasync`, and `IPMICTL_RECEIVE_MSG*` expose them to userspace.
- `ioctl` handles sending commands, timed sends, command registration/unregistration, address/LUN settings, timing-parameter configuration, and maintenance mode.
- Compatibility handlers translate 32-bit structures on 64-bit kernels.

## Dependencies
- OpenIPMI core (`linux/ipmi.h` APIs), character device infrastructure, class/device model, compat layer, wait queues, spinlocks, and mutexes.

## Integration Points
- Creates the primary userspace ABI for host-side IPMI applications.
- Consumes events from the OpenIPMI message handler and returns them via queue semantics rather than direct synchronous calls.

## Risks
- Queue ordering and put-back logic are delicate; the `recv_mutex` exists specifically to avoid out-of-order reinsertion when copyout fails.
- A large ioctl surface increases ABI fragility.
- `ipmi_release()` destroys the user before freeing any queued receive messages, so understanding the handler/core lifetime contract is important.

## Test/Build Signals
- Successful init logs `ipmi device interface`.
- Runtime validation should cover send/receive ioctls, poll/fasync behavior, compat ioctls, and device creation/removal as SMI interfaces appear and disappear.
