# Research: sources/linux/net/ncsi/internal.h

## Purpose

This header defines the private NC-SI subsystem model shared by command, response, asynchronous event, netlink, and management code. It captures package/channel topology, capabilities, modes, request tracking, VLAN state, OEM constants, state-machine values, and internal function prototypes.

## Important APIs and Data Structures

Important structures include `struct ncsi_channel_version`, `struct ncsi_channel_cap`, `struct ncsi_channel_mode`, MAC/VLAN filter structures, `struct ncsi_channel_stats`, `struct ncsi_channel`, `struct ncsi_package`, `struct ncsi_request`, `struct vlan_vid`, `struct ncsi_dev_priv`, and `struct ncsi_cmd_arg`.

The header also defines package/channel encoding macros such as `NCSI_PACKAGE_INDEX()`, `NCSI_CHANNEL_INDEX()`, `NCSI_TO_CHANNEL()`, `NCSI_MAX_PACKAGE`, and `NCSI_MAX_CHANNEL`; capability and mode indexes; channel states; monitor states; request flags; and NC-SI device state-machine constants for probe, config, and suspend phases.

## Control Flow

Control flow is represented primarily by `ncsi_dev_state_*` constants. The management worker transitions through probe states to enumerate packages/channels, config states to select and program a channel, and suspend states to disable or deselect channels. `struct ncsi_request` tracks outstanding packet IDs and timers so response handlers can release requests and continue event-driven state-machine progress.

## Dependencies

The header depends on kernel list, timer, spinlock, skbuff, netdevice, generic netlink, and public `struct ncsi_dev` definitions. It is included by every NC-SI implementation file in this group and ties them to common private state.

## Integration Points

`ncsi-manage.c` owns allocation and state transitions for `ncsi_dev_priv`, packages, channels, and requests. `ncsi-cmd.c` consumes `struct ncsi_cmd_arg` to build packets. `ncsi-rsp.c` updates capabilities, filters, modes, stats, package UUIDs, and pending MAC addresses. `ncsi-aen.c` reacts to asynchronous events using channel and device state. `ncsi-netlink.c` exposes this private state to user space and sends raw command responses.

## Risks

This header is a shared contract; changes can have wide effects across all NC-SI objects. State values are bit-patterned by major/minor masks, so new states must preserve grouping. Filter sizes are firmware-provided and allocated at runtime, making bounds checks important in response handlers. Request flags are bit values, but some source checks compare exact equality rather than bit presence, so adding combined flags would need review.

## Test and Build Signals

Build signals include all NC-SI objects compiling against this shared contract and external drivers resolving exported NC-SI APIs. Runtime signals include stable package/channel enumeration, correct netlink dumps of versions/VLANs/active state, successful request allocation/free under timeout and response paths, and clean teardown through `ncsi_unregister_dev()`.
