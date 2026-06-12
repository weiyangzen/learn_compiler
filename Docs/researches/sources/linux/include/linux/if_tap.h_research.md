# Research: sources/linux/include/linux/if_tap.h

## Purpose
This header defines shared TAP character-device and virtual-interface structures plus helper entry points for TAP socket/ring access and queue management.

## Important APIs/Data Structures
`tap_get_socket()` and `tap_get_ptr_ring()` expose file-backed TAP internals when `CONFIG_TAP` is enabled, with error-pointer stubs otherwise. `MAX_TAP_QUEUES` caps multiqueue TAP instances. `struct tap_dev` tracks the netdevice, flags, RCU array of active queues, all-queue list, queue counts, feature state, minor number, and callbacks for feature/drop accounting. `struct tap_queue` embeds sock/socket state, vnet header size, TAP device pointer, file, flags, queue index, enabled state, list node, and pointer ring. Queue/device management functions are declared.

## Control Flow
Open character devices create queues that attach to a TAP netdevice. RX handling uses `tap_handle_frame()`, queues are resized/deleted, and cdev/minor helpers manage device nodes. Disabled builds return `-EINVAL` error pointers for accessor helpers.

## Dependencies
It depends on socket, SKB array/pointer-ring, file/socket forward declarations, cdev/dev_t context, and optional TAP configuration.

## Integration Points
TAP, macvtap-like users, virtualization networking, multiqueue virtio setups, and char-device registration use this contract.

## Risks
RCU-protected queue arrays and file/socket lifetimes are sensitive. Callers must treat disabled helpers as error pointers. Queue count must not exceed `MAX_TAP_QUEUES`.

## Test/Build Signals
Signals include TAP enabled/disabled builds, multiqueue open/close tests, queue resize tests, virtio-net TAP traffic, and RCU/lockdep validation.
