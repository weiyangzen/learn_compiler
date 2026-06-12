# Research: sources/linux/arch/um/drivers/vhost_user.h

## Purpose
- Defines the vhost-user protocol structures, request numbers, flags, and feature bits used by UML's virtio-over-socket transport.

## Important APIs/Data Structures
- Key types include declared structs `vhost_user_header`, `vhost_user_config`, `vhost_user_vring_state`, `vhost_user_vring_addr`, `vhost_user_mem_region`, `vhost_user_mem_regions` and declared enums `vhost_user_request`, `vhost_user_slave_request`.
- Important constants/macros include `VHOST_USER_FLAG_REPLY`, `VHOST_USER_FLAG_NEED_REPLY`, `VHOST_USER_F_PROTOCOL_FEATURES`, `VHOST_USER_PROTOCOL_F_MQ`, `VHOST_USER_PROTOCOL_F_REPLY_ACK`, `VHOST_USER_PROTOCOL_F_SLAVE_REQ`, `VHOST_USER_PROTOCOL_F_CONFIG`, `VHOST_USER_PROTOCOL_F_INBAND_NOTIFICATIONS`, `VHOST_USER_VRING_INDEX_MASK`, `VHOST_USER_VRING_POLL_MASK`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.

## Dependencies
- Driver dependencies lean on the UML host abstraction layer (`os.h`, `um_malloc.h`, IRQ helpers, or logic-I/O helpers) rather than direct host syscalls alone.

## Integration Points
- Its integration points are the surrounding UML driver stack and the host-resource abstractions it uses to surface guest-visible devices or channels.

## Risks
- Memory-layout assumptions are sensitive here, so off-by-one ranges, stale sync markers, or wrong protection bits can turn into hard-to-debug guest faults.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
