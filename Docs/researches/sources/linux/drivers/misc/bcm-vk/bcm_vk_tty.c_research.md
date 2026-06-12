# Research: sources/linux/drivers/misc/bcm-vk/bcm_vk_tty.c

## Purpose
Implements TTY devices backed by Broadcom VK BAR1 circular buffers, allowing host user space to exchange serial-style data with VK firmware channels.

## Important APIs/Data Structures
Important entry points are `bcm_vk_tty_init`, `bcm_vk_tty_exit`, `bcm_vk_tty_irqhandler`, `bcm_vk_tty_terminate_tty_user`, and `bcm_vk_tty_wq_exit`. TTY operations are `bcm_vk_tty_open`, `bcm_vk_tty_close`, `bcm_vk_tty_write`, and `bcm_vk_tty_write_room`. `struct bcm_vk_tty_chan` documents the BAR channel layout with size, write index, read index, and data area.

## Control Flow
Initialization allocates a raw dynamic TTY driver, registers it, registers each VK TTY port device, and creates a single-thread workqueue. Open validates the TTY index and firmware readiness bit, records pid and BAR offsets, snapshots channel sizes and indices, marks the port open, and starts a polling timer when IRQs are not enabled. The timer or IRQ queues work. The work handler checks card status, walks open ready channels, reads firmware write index, copies available bytes from the firmware-to-host circular buffer into the TTY flip buffer, pushes the flip buffer, and writes back the host read index. Writes copy bytes into the host-to-firmware circular buffer, update the write index, and ring the TTY doorbell. Close marks the port closed and deletes the polling timer when the last opener exits.

## Dependencies
Depends on `bcm_vk.h` for device state, BAR accessors, status macros, `BCM_VK_NUM_TTY`, and `struct bcm_vk_tty`. Uses Linux TTY core, tty ports, flip buffers, timers, workqueues, and signal helpers.

## Integration Points
TTY devices are children of the VK PCI device and use BAR1 channel memory plus a BAR0 doorbell. `bcm_vk_tty_terminate_tty_user` integrates with driver reset/removal paths by killing processes recorded during open.

## Risks
`write_room` returns `to_size - 1` without checking actual circular-buffer occupancy, and `write` does not bound `count` against free space, so overflow prevention depends on higher layers or firmware tolerance. Polling is used as a temporary interrupt substitute. Opened pids are killed by pid number lookup, which is coarse if stale.

## Test/Build Signals
Build requires TTY core APIs and the VK core definitions. Runtime signals include TTY device registration, successful open only when card status bits are set, data visible through TTY reads/writes, workqueue activity from timer/IRQ, and error logs for invalid firmware write indices.
