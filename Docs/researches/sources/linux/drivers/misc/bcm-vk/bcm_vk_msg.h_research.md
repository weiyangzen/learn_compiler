# Research: sources/linux/drivers/misc/bcm-vk/bcm_vk_msg.h

## Purpose
Defines the Broadcom VK messaging ABI-facing structures used by the driver to describe firmware queues, fixed-size message blocks, per-open contexts, pending work entries, and per-channel queue state.

## Important APIs/Data Structures
`struct bcm_vk_msgq` mirrors queue control metadata exposed in BAR1: type, number, start offset, read/write indices, size, next offset, and doorbell offset. `struct bcm_vk_sync_qinfo` stores the driver's parsed copy of BAR queue information. `struct vk_msg_blk` is the 16-byte message atom with function ID, size, transport ID, context ID, command, and argument. `struct bcm_vk_ctx` tracks a file/session, pid, queue number, pending read count, DMA count, and wait queue. `struct bcm_vk_wkent` binds a user request, DMA descriptors, response message, internal/user message IDs, and sequence number. `struct bcm_vk_msg_chan` groups queue pointers, mutex/spinlock protection, pending lists, and sync info.

## Control Flow
This header has no executable flow. Its layout drives the flow in `bcm_vk_msg.c`: queue sync fills `bcm_vk_sync_qinfo`, writes construct `bcm_vk_wkent` with inline `to_v_msg[]`, responses attach to the same work entry, and reads consume entries from per-channel pending lists.

## Dependencies
Includes `<uapi/linux/misc/bcm_vk.h>` and `bcm_vk_sg.h`. It depends on kernel list, miscdevice, atomic, and wait queue types through the including compilation unit or common driver headers.

## Integration Points
The structures are shared across the VK message transport implementation and scatter-gather support. `vk_msg_blk` fields and constants are part of the contract with user space and firmware. Queue count and context count constants bound the runtime allocation model in the parent `struct bcm_vk`.

## Risks
Structure layout is hardware/firmware sensitive. Any change to `vk_msg_blk` size, queue metadata offsets, or transport ID bit packing can break BAR ring interpretation. The flexible array `to_v_msg[]` relies on callers allocating enough space for message blocks and optional in-band SGL data.

## Test/Build Signals
Compile-time checks are implicit through users in `bcm_vk_msg.c` and `bcm_vk_sg.c`. Runtime validation comes from queue sync logs, message size checks against queue sizes, and user read/write behavior through the misc device.
