# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/usb.c

## Purpose
`usb.c` is the mwifiex USB bus driver. It probes supported USB devices, discovers endpoints, downloads firmware when needed, submits RX/TX URBs, routes received command/event/data payloads into the core driver, implements suspend/resume/disconnect/coredump hooks, and provides the USB `mwifiex_if_ops` backend.

## Important APIs/Data Structures
Important routines include `mwifiex_usb_probe`, `mwifiex_usb_disconnect`, `mwifiex_usb_suspend`, `mwifiex_usb_resume`, `mwifiex_usb_rx_complete`, `mwifiex_usb_tx_complete`, `mwifiex_usb_submit_rx_urb`, synchronous read/write helpers, USB port resync/readiness helpers, TX aggregation helpers, firmware download helpers, device registration/unregistration, `mwifiex_usb_cmd_event_complete`, wakeup helpers, and module registration. Key structures are `usb_card_rec`, `urb_context`, `usb_tx_data_port`, `usb_tx_aggr`, `tx_aggr_tmr_cnxt`, `fw_header`, `fw_sync_header`, `fw_data`, `mwifiex_adapter`, and USB core descriptors/URBs.

## Control Flow
Probe classifies boot state by product ID, scans endpoints for command/event and data pipes, validates descriptors for firmware-download devices, stores card data, and calls `mwifiex_add_card`. RX URB completion decrements pending counters, validates status/removal/suspend state, sizes the skb to actual length, and calls `mwifiex_usb_recv`. That receiver separates command responses, events, and data based on endpoint and interface header, then marks adapter state and queues main work. TX completion clears command/data sent state, completes data skbs, unblocks data ports, resyncs multichannel state, and schedules main work. Suspend enables host sleep and kills URBs; resume resubmits RX URBs and cancels host sleep if active.

## Dependencies
The file includes `main.h` and `usb.h`, and depends on Linux USB APIs, completions, timers, skb queues, firmware request/download machinery, mwifiex core registration, command/event processing, host sleep helpers, TX completion, and coredump support.

## Integration Points
The static `usb_driver` registers with the USB core and connects to the mwifiex core through `usb_ops`. Generic TX/RX code uses `if_ops.host_to_card`, `if_ops.is_port_ready`, command/event completion, and wakeup hooks supplied here. Firmware names and USB constants are defined in `usb.h`.

## Risks
URB ownership and skb lifetime are complex because command endpoint buffers are reused while data endpoint buffers are freed/resubmitted. Suspend/removal races depend on work flags and URB status interpretation. TX aggregation uses per-port timers, locks, and skb lists, making accounting and flush behavior high risk. The inspected source snapshot contains duplicated statements near RX completion/probe, which should be checked by a build.

## Test/Build Signals
Validation should include USB probe in firmware-download and firmware-ready modes, endpoint discovery, firmware download, command/event RX, data RX/TX, TX aggregation timeout/flush, multichannel port resync, suspend/resume with host sleep, disconnect, coredump trigger, and module load/unload. Build output should be reviewed for duplicate or malformed code in this snapshot.
