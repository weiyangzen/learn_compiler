# Research: sources/linux/drivers/media/rc/rc-ir-raw.c

## Purpose
This file implements rc-core raw IR pulse/space event handling. It buffers raw events from interrupt-context drivers, runs protocol decoders in a kernel thread, forwards events to LIRC, manages raw protocol handlers, and provides raw IR encoding helpers for transmit and wakeup use cases.

## Important APIs/data structures
Global state includes `ir_raw_client_list`, `ir_raw_handler_list`, `ir_raw_handler_lock`, and `available_protocols`. Publicly exported APIs include `ir_raw_event_store`, `ir_raw_event_store_edge`, `ir_raw_event_store_with_timeout`, `ir_raw_event_store_with_filter`, `ir_raw_event_set_idle`, `ir_raw_event_handle`, `ir_raw_gen_manchester`, `ir_raw_gen_pd`, `ir_raw_gen_pl`, `ir_raw_encode_scancode`, `ir_raw_encode_carrier`, `ir_raw_handler_register`, and `ir_raw_handler_unregister`.

Per-device state is the `struct ir_raw_event_ctrl` allocated in `ir_raw_event_prepare`: a KFIFO, decode thread, edge timer, idle/current event tracking, and protocol-specific decoder state from the private header.

## Control flow
Drivers store raw events into the per-device KFIFO. `ir_raw_event_handle` wakes the `ir_raw_event_thread`, which drains the FIFO under `ir_raw_handler_lock`, validates basic timing sanity, dispatches each event to enabled handlers, forwards it to LIRC, and remembers the previous event.

Edge-only hardware uses `ir_raw_event_store_edge` and `ir_raw_event_store_with_timeout` to derive durations from timestamps and arm `edge_handle`. The timer either injects a timeout event when the device has been quiet for `dev->timeout` or rearms itself until that timeout is reached. Filtered storage merges adjacent same-type events and enters idle on long spaces.

Protocol changes call each handler's raw register/unregister hooks and adjust the device timeout to satisfy selected decoders. Encoder helpers generate raw event arrays for common modulation families and locate protocol-specific encoders through registered raw handlers.

## Dependencies
The file depends on kthreads, mutexes, kmods for lazy protocol module loading through `ir_raw_load_modules` in `rc-main.c`, KFIFO state from `rc-core-priv.h`, timer APIs, LIRC hooks, and rc-core device fields such as `enabled_protocols`, `timeout`, `min_timeout`, and `max_timeout`.

## Integration points
Hardware drivers integrate by calling the event store functions and `ir_raw_event_handle`. Decoder modules integrate by registering `struct ir_raw_handler`. rc-main integrates through `ir_raw_event_prepare/register/unregister/free`, protocol changes, and raw encoding for wakeup filters or transmit paths.

## Risks
The decode thread holds `ir_raw_handler_lock` while draining all queued events and invoking decoder callbacks, so slow decoders can delay protocol changes and other raw clients. FIFO overflow returns `-ENOSPC`, but callers vary in how they react. Edge timeout behavior relies on timestamp accuracy and timer scheduling. Handler unregistration disables protocols on all raw clients, so decoder module removal has cross-device effects.

## Test/build signals
Exported symbols provide strong linkage signals for hardware drivers and decoders. Useful tests include FIFO overflow, edge-only receive, idle transitions, protocol enable/disable, decoder module load/unload, LIRC event delivery, raw encoding success and `-ENOBUFS` behavior, and timeout clamping.
