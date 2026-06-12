# Research: sources/linux/drivers/ps3/ps3-vuart.c

## Purpose
This file implements the PS3 virtual UART bus layer. It provides a byte-stream link between guest OS and PS3 system services, including exported read/write/interrupt helper APIs and registration wrappers for VUART port drivers.

## Important APIs/Data Structures
`struct ps3_vuart_port_priv` stores per-port interrupt mask, TX and RX list buffers, async work, held RX byte count, locks, and stats. `struct list_buffer` holds queued TX or RX bytes. `vuart_bus_priv` stores the shared ports bitmap, virtual IRQ, probe mutex, use count, and active port devices. Exported APIs include trigger setters/getters, interrupt enable/disable helpers, `ps3_vuart_write()`, `ps3_vuart_read()`, `ps3_vuart_clear_rx_bytes()`, `ps3_vuart_read_async()`, `ps3_vuart_cancel_async()`, and VUART port-driver register/unregister functions.

## Control Flow
Core init checks PS3 LV1 firmware and initializes the probe mutex. Port-driver registration installs generic system-bus probe/remove/shutdown wrappers. Probe obtains the shared VUART IRQ on first use, rejects busy ports, allocates per-port state, clears stale RX bytes, enables RX interrupts, sets low TX/RX triggers, and calls the concrete port driver's probe. Writes attempt an immediate LV1 write when the TX queue is empty, then queue unwritten bytes and enable TX interrupts. Reads queue available LV1 RX bytes into list buffers and return requested bytes or `-EAGAIN`. RX interrupts queue bytes and schedule port-driver work when an async trigger threshold is reached; TX interrupts drain queued buffers. Remove and shutdown disable async/interrupt resources, with shutdown preserving polling usability for system-manager final power operations.

## Dependencies
The driver depends on PS3 LV1 virtual UART hypercalls, PS3 IRQ setup/destruction, PS3 system bus infrastructure, workqueues, spinlocks, linked lists, firmware feature detection, and physical-to-LPAR address translation helpers.

## Integration Points
VUART port drivers such as PS3 system manager register through `ps3_vuart_port_driver_register()`. The shared interrupt bitmap identifies ports needing service, and port drivers receive async work callbacks after enough RX bytes are buffered. Port 0 is used for PS3 AV settings and port 2 for system manager according to comments.

## Risks
The interrupt handler computes the active port from a shared bitmap and assumes active devices exist; invalid conditions trigger `BUG_ON()`. The shared IRQ `use_count` is asserted to be at most two, matching known platform ports. RX buffer allocation in interrupt context uses `GFP_ATOMIC` and can fail. `ps3_vuart_cancel_async()` writes the trigger without locking. Disconnect interrupts are unsupported and intentionally hit `BUG_ON()`. Shutdown cleanup allows polling after interrupts are removed, which callers must understand.

## Test/Build Signals
Build output is `ps3-vuart` under `CONFIG_PS3_VUART` with exported GPL symbols. Runtime signals include firmware feature check success, VUART IRQ setup, concrete port-driver probe success, successful LV1 read/write byte counters, async work scheduling when RX thresholds are met, and clean shared IRQ teardown when the final port is removed.
