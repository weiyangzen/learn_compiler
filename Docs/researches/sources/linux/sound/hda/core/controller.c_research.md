# Research: sources/linux/sound/hda/core/controller.c

## Purpose
This file implements low-level HD-audio controller helpers for CORB/RIRB command transport, immediate-command PIO transport, capability parsing, link reset, chip start/stop, interrupt handling, DMA page allocation, and default codec-link power tracking.

## Important APIs/Data Structures
- `snd_hdac_bus_init_cmd_io()` programs CORB/RIRB DMA buffers, pointers, sizes, interrupts, and unsolicited response enable.
- `snd_hdac_bus_stop_cmd_io()` stops command DMA and disables unsolicited responses.
- `snd_hdac_bus_send_cmd()` and `snd_hdac_bus_get_response()` dispatch to CORB/RIRB or PIO implementations.
- `snd_hdac_bus_update_rirb()` processes response ring entries and wakes response waiters.
- `snd_hdac_bus_parse_capabilities()` records ML, GTS, PP, SPB, and DRSM capability base addresses.
- `snd_hdac_bus_reset_link()`, `snd_hdac_bus_init_chip()`, and `snd_hdac_bus_stop_chip()` manage controller reset/start/stop.
- `snd_hdac_bus_handle_stream_irq()` acknowledges stream interrupts and invokes a caller callback.
- `snd_hdac_bus_alloc_stream_pages()` and `snd_hdac_bus_free_stream_pages()` allocate/free BDL, position-buffer, and ring-buffer DMA pages.

## Control Flow
Chip init resets the link, clears interrupts, initializes command rings, enables controller interrupts, programs the position buffer, and marks `chip_init`. Command send either writes an immediate command register and waits for `IRV`, or inserts a verb into CORB while tracking outstanding responses per codec address. RIRB update drains hardware entries, separates unsolicited events from solicited responses, updates per-address response state, and wakes waiters. Chip stop disables stream/controller interrupts, stops command I/O, clears position-buffer registers, and clears `chip_init`.

## Dependencies
The file depends on HDA register definitions, DMA allocation APIs, waitqueues, timing helpers, locks, and the `struct hdac_bus`/`struct hdac_stream` model. It is consumed by both PCI and platform `azx` wrappers.

## Integration Points
Controller front ends call these helpers through shared `azx_*` wrappers or bus ops. `bus.c` uses the command/response functions as default bus ops. Extended controller support uses command DMA init/stop when powering multilinks. Stream code depends on allocated BDL and position buffers initialized here.

## Risks
Hardware timing is sensitive: CORBRP reset, RIRB waits, link reset, and capability traversal all use bounded polling and can fail on nonconforming controllers. `snd_hdac_bus_get_response_rirb()` has separate polling and interrupt modes and must finish waitqueue state correctly. Capability parsing stops after `HDAC_MAX_CAPS` to avoid loops, but unknown capabilities are logged as errors. DMA address offset handling must match platform address translation.

## Test/Build Signals
Runtime signals include successful CORB/RIRB command exchange, codec discovery through `STATESTS`, stable unsolicited events, no "spurious response" floods, stream IRQ callbacks firing, and clean DMA allocation/free. Build signals are exported symbols resolving for controller and extended-core users.
