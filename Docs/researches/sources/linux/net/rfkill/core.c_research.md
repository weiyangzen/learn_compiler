# Research: sources/linux/net/rfkill/core.c

## Purpose
This file implements the rfkill core subsystem. It provides driver-facing allocation/registration/state APIs, sysfs attributes, `/dev/rfkill` event and control operations, global state handling, optional LED triggers, optional input-handler coordination, polling, suspend/resume behavior, and subsystem initialization.

## Important APIs and Data Structures
- `struct rfkill` is the internal device object with state bits, hard-block reasons, ops, device, list node, work items, polling state, and optional LED trigger.
- `struct rfkill_data` tracks one open `/dev/rfkill` file descriptor and its event queue.
- Driver APIs include `rfkill_alloc()`, `rfkill_register()`, `rfkill_unregister()`, `rfkill_destroy()`, `rfkill_set_hw_state_reason()`, `rfkill_set_sw_state()`, `rfkill_init_sw_state()`, `rfkill_set_states()`, `rfkill_blocked()`, and `rfkill_soft_blocked()`.
- Input-facing global APIs include `rfkill_switch_all()`, `rfkill_epo()`, `rfkill_restore_states()`, `rfkill_remove_epo_lock()`, and state query helpers.
- File operations implement open/read/write/poll/ioctl/release for `/dev/rfkill`.

## Control Flow
Initialization sets default global software state, registers the rfkill class, registers the misc device, registers global LED triggers, and optionally initializes the input handler. Drivers allocate an rfkill object, optionally seed initial state, then register it. Registration assigns a stable index, adds the device, registers per-device LED trigger support, starts polling work if supplied, schedules global sync when needed, updates global LED triggers, and sends an ADD event to open file descriptors.

State changes go through `rfkill_set_block()` for software requests, which optionally queries hardware, updates previous/current bits around the driver's `set_block()` callback, restores state on callback failure, updates LED triggers, and emits events. Hardware state changes update hard-block reason bits and schedule uevent work. Sysfs and `/dev/rfkill` writes call the same state machinery under `rfkill_global_mutex`.

`/dev/rfkill` open snapshots all registered rfkill devices as ADD events, then joins the global fd list. Read returns queued events, write applies per-device or all-device soft-block changes, ioctl can disable input handling for that fd or negotiate event size, and release removes the fd and clears queued events.

## Dependencies
The file depends on Linux device class, miscdevice, workqueue, waitqueue, poll, capability, LED trigger, input-guarded symbols, and public rfkill headers. It includes the local `rfkill.h` for input bridge prototypes and global control helpers.

## Integration Points
Platform and bus drivers call the exported rfkill APIs. `input.c` calls the global switch/EPO helpers when hotkeys or switches fire. `rfkill-gpio.c` registers a concrete rfkill provider using `rfkill_alloc()` and `rfkill_register()`. Userspace integrates through sysfs under the rfkill class and through `/dev/rfkill` events and writes.

## Risks
The file explicitly notes coarse global locking and possible driver lock inversion hazards when driver callbacks are invoked under global operations. Event queues are bounded per fd, so excessive events can be dropped. State bits distinguish hardware block, current software block, previous software block, and in-progress set_block; mistakes can produce stale user-visible state. Input disabling is per open fd but controlled through a global atomic, so release paths must balance it.

## Test and Build Signals
Build signals include successful combinations with and without `CONFIG_RFKILL_LEDS` and `CONFIG_RFKILL_INPUT`. Runtime signals include `/dev/rfkill` creation, sysfs attributes (`name`, `type`, `state`, `soft`, `hard`, `hard_block_reasons`), ADD/CHANGE/DEL events, CAP_NET_ADMIN enforcement on writes, LED trigger updates, polling callbacks firing, and clean unregister/destroy without pending work.
