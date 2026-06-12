# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/event.h

## Purpose
This header exposes the event worker entry point used by qtnfmac core and transport code.

## Important APIs/Data Structures
The only public declaration is `qtnf_event_work_handler(struct work_struct *work)`. It operates on `bus->event_work`, recovers the containing `qtnf_bus`, and drains the transport event queue. The header includes `qlink.h` because event parsing is QLINK-protocol based, although the detailed structures are used in `event.c`.

## Control Flow
There is no executable control flow in the header. It declares the workqueue callback that `core.c` binds with `INIT_WORK` during driver attach. When the transport layer queues events, the work item eventually enters `event.c` for dispatch.

## Dependencies
The header includes kernel module/kernel headers and local `qlink.h`. Any file including it must have access to `struct work_struct`. The implementation additionally depends on `core.h`, `bus.h`, cfg80211, transport, and qtnfmac utility helpers.

## Integration Points
`core.c` initializes the bus event work item to this handler. Transport receive code schedules that work after receiving firmware event messages. `event.c` implements the callback and routes QLINK events to cfg80211.

## Risks
Because this header exposes only one function, risk is mostly lifecycle-related: the work item must not run after the bus or transport queue has been destroyed. Any signature change must be reflected in the `INIT_WORK` call in core.

## Test/Build Signals
Compile qtnfmac core and event objects together to catch callback signature drift. Runtime checks should verify that queued firmware events are processed after core attach and that work is quiesced during detach/remove.
