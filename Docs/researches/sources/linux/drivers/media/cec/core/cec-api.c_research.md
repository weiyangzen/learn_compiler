# Research: sources/linux/drivers/media/cec/core/cec-api.c

## Purpose
This file implements the `/dev/cec*` character-device file operations and ioctl interface for userspace CEC clients.

## Important APIs/Data Structures
The exported object is `cec_devnode_fops`. Important handlers include `cec_open`, `cec_release`, `cec_poll`, and `cec_ioctl`. Ioctl helpers cover `CEC_ADAP_G_CAPS`, physical and logical address get/set, connector info, `CEC_TRANSMIT`, `CEC_RECEIVE`, `CEC_DQEVENT`, `CEC_G_MODE`, and `CEC_S_MODE`. State is stored per file in `struct cec_fh` and shared through `struct cec_adapter`.

## Control Flow
`cec_open()` allocates a file handle, initializes receive/event queues, gets an adapter reference, queues initial state events, optionally reads HPD/5V pin state, and links the handle into the devnode list. `cec_ioctl()` validates registration and dispatches to command-specific helpers. Transmit and address-setting ioctls lock the adapter and delegate to adapter-core helpers. Receive and event dequeue operations wait on the file-handle waitqueue in blocking mode or return `-EAGAIN` in nonblocking mode. `cec_release()` unregisters exclusive roles, decrements monitor counters, detaches pending transfers, frees queued messages/events, and drops the adapter reference.

## Dependencies
The file depends on Linux character-device, poll, waitqueue, copy-to/from-user, capability, and file-handle primitives. It calls internal CEC adapter helpers from `cec-priv.h` and optional pin helpers from `cec-pin-priv.h`.

## Integration Points
`cec-core.c` registers `cec_devnode_fops` with each CEC device node. `cec-adap.c` supplies message transmit, event queue, and monitor counter helpers. Pin-capable adapters provide initial HPD/5V reads through `struct cec_pin_ops`.

## Risks
The ioctl layer is a userspace boundary, so structure copying and padding handling matter; the file explicitly uses `memcpy` for `cec_log_addrs` to avoid leaking padding. Mode transitions must keep exclusive initiator/follower and monitor counters consistent. Capability checks protect raw transmit and monitor modes. Failure to clean pending transfers on release can leave blocked callers or dangling file-handle references.

## Test/Build Signals
Signals include successful open/close of `/dev/cec*`, correct `poll()` readiness for tx/rx/events, ioctl ABI behavior under blocking and nonblocking modes, permission checks for raw and monitor operations, and clean file-handle teardown while transfers are pending.
