# Research: sources/linux/drivers/usb/host/sl811-hcd.c

## Purpose
`sl811-hcd.c` implements the Linux USB host-controller driver for the Cypress/ScanLogic SL811HS USB 1.1 host controller. It is a PIO-only HCD that exposes the SL811HS as a one-port root hub, drives packet-level transfers through the chip transfer registers, handles connect/reset/suspend/resume signaling, and registers as the `sl811-hcd` platform driver. The file explicitly supports host mode only; the chip's peripheral/OTG roles are not implemented here.

## Important APIs and Data Structures
- `sl811h_hc_driver` is the `struct hc_driver` handed to usbcore. It provides `.irq`, `.start`, `.stop`, URB queue/dequeue, endpoint disable, frame number, root hub, and optional bus power-management callbacks.
- `sl811h_probe()` and `sl811h_remove()` bind the HCD to a platform device with two register resources, one IRQ, and optional `struct sl811_platform_data`.
- `struct sl811` and `struct sl811h_ep` come from `sl811.h`; this file fills their schedule, transfer, stats, timer, port-status, and board-data fields.
- Packet builders `setup_packet()`, `status_packet()`, `in_packet()`, and `out_packet()` program the SL811 transfer registers and internal packet RAM.
- `port_power()`, `sl811h_hub_control()`, `sl811h_hub_status_data()`, and `sl811h_timer()` implement the virtual root hub.
- `sl811h_debug_show()` exposes controller, IRQ, queue, and periodic-load state through debugfs file `sl811h`.

## Control Flow
Probe validates resources, maps memory or I/O register pairs, allocates a `usb_hcd`, initializes the `sl811` lock, timer, async list, board data, and register pointers, powers the port off, verifies the chip revision, then calls `usb_add_hcd()`. Starting the HCD marks it running, derives wakeup and power budget from platform data, and calls `port_power(sl811, 1)`.

URB submission allocates or reuses a per-endpoint `sl811h_ep`, validates max packet size, initializes PID/toggle/control bits, links the URB to usbcore, and inserts the endpoint on either the async list or sparse periodic schedule. `start_transfer()` chooses the next endpoint and `start()` programs an A-bank transaction after checking remaining frame clocks. Completion arrives through `sl811h_irq()`, which acknowledges IRQ causes, calls `done()` for packet completion, advances SOF periodic scheduling, handles insert/remove and wake events, and restarts transfers when the port is enabled.

`done()` translates SL811 packet status into URB progress. ACK advances toggles and actual length, NAK retries, STALL returns `-EPIPE`, and repeated errors return `-ETIME`, `-EOVERFLOW`, or `-EPROTO`. `finish_request()` unlinks and gives back completed URBs, then deschedules empty async or periodic endpoints and updates bandwidth accounting.

Root hub control requests update `sl811->port1`, force reset or resume signaling with `SL11H_CTL1MASK_SE0` or `SL11H_CTL1MASK_K`, and use `sl811h_timer()` to complete timed signaling and re-enable packet interrupts.

## Dependencies
The driver depends on usbcore HCD APIs, platform-device resources, debugfs/seq_file, timers, spinlocks, and SL811 register definitions in `sl811.h`. Board-specific hooks are supplied through `linux/usb/sl811.h` platform data, especially `port_power`, `reset`, `power`, `potpg`, and `can_wakeup`. The PCMCIA wrapper in `sl811_cs.c` imports the exported `sl811h_driver`.

## Integration Points
The platform driver name is `sl811-hcd`, with `MODULE_ALIAS("platform:sl811-hcd")`. It accepts memory or I/O register resources for address/data registers plus one IRQ resource. usbcore uses the HCD callbacks for all URB and hub operations. Debug consumers can read `/sys/kernel/debug/usb/sl811h` when debugfs is available. PM hooks call bus suspend/resume or power-cycle the port depending on system sleep state.

## Risks
Only one transfer bank is enabled by default (`USE_B` is undefined), which limits throughput and simplifies but narrows exercised paths. Isochronous support is conditional and notes that `urb->iso_frame_desc[]` is ignored in packet handling. The root hub timer also serves as an I/O watchdog under `QUIRK3`, which is useful for lost interrupts but can hide IRQ-triggering problems. Resource setup relies on board/platform code to provide correct register order, trigger polarity, and reset/power hooks. Endpoint disable waits briefly and warns if the queue remains non-empty, so stuck hardware can leave delayed cleanup behavior.

## Test and Build Signals
Build coverage comes from enabling the SL811 HCD platform driver and compiling against usbcore, platform, debugfs, and `sl811.h`. Runtime smoke signals include successful chip revision detection, `usb_add_hcd()` success, root hub enumeration, connect/reset status changes, packet completion IRQ counters, and no persistent "init error", "bad ep pid", "not empty", or lost-interrupt debug output.
