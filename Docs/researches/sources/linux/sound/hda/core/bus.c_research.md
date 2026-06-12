# Research: sources/linux/sound/hda/core/bus.c

## Purpose
This file implements the base HD-audio bus object lifecycle, verb execution serialization, unsolicited-event queueing, codec list management, optional aligned MMIO access, and generic codec-link power tracking.

## Important APIs/Data Structures
- `snd_hdac_bus_init()` initializes `struct hdac_bus` fields, locks, lists, work item, waitqueue, default ops, IRQ state, and SDO limit.
- `snd_hdac_bus_exit()` cancels unsolicited work and checks that streams/codecs were removed.
- `snd_hdac_bus_exec_verb()` and `snd_hdac_bus_exec_verb_unlocked()` serialize or execute bus verbs through `hdac_bus_ops`.
- `snd_hdac_bus_queue_event()` and `snd_hdac_bus_process_unsol_events()` buffer and dispatch unsolicited codec events.
- `snd_hdac_bus_add_device()` and `snd_hdac_bus_remove_device()` maintain codec lists, address table, powered bitmap, and codec count.
- `snd_hdac_codec_link_up()` and `snd_hdac_codec_link_down()` call custom link power ops or default tracking.

## Control Flow
Bus initialization zeroes the object, installs operations, initializes lists and synchronization, and sets defaults such as `sdo_limit = 8`. Verb execution takes `cmd_mutex`, sends through the bus command op, handles `-EAGAIN` by draining pending responses, and optionally waits for a response. Interrupt handlers queue unsolicited responses into a ring and schedule work; the work item drains queued events under `reg_lock`, resolves the codec by address, drops the lock, and calls the codec driver's `unsol_event()` callback. Device add/remove update both list and direct address lookup table.

## Dependencies
The file depends on core HDA types, register/trace helpers, kernel workqueues, locks, and device model support. Default bus operations are provided by controller code in this same core area.

## Integration Points
Controller drivers call `snd_hdac_bus_init()` during controller creation and `snd_hdac_bus_exit()` during teardown. Codec device initialization calls add/remove helpers. RIRB interrupt handling queues unsolicited events here, and codec drivers receive them through `struct hdac_driver`. Extended bus support overrides link power through `bus->ops->link_power`.

## Risks
The unsolicited queue overwrites old entries if producers outrun the worker because it advances a fixed-size write pointer without explicit overflow handling. Verb execution correctness depends on bus ops obeying command/response ordering. Device removal flushes unsolicited work after clearing address table, which prevents late dispatch but requires callers to avoid using removed codec pointers. Aligned MMIO helpers are compiled only under `CONFIG_SND_HDA_ALIGNED_MMIO`.

## Test/Build Signals
Build requires base HDA core. Runtime signals include successful codec enumeration, reliable verb responses, delivered unsolicited jack/codec events, clean bus exit without list warnings, and correct aligned MMIO behavior on platforms that select it.
