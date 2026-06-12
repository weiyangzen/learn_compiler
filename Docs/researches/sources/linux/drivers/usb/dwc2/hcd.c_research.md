# Research: sources/linux/drivers/usb/dwc2/hcd.c

## Purpose

`hcd.c` is the core host-controller implementation for the Synopsys DesignWare HS OTG DWC2 controller. It implements the Linux `hc_driver` host API, initializes host-mode hardware state, translates USB URBs into DWC2 queue heads, transfer descriptors, and host-channel register programming, emulates the single-port root hub, and manages host suspend, resume, hibernation, partial power down, and clock gating.

The file is the central bridge between the Linux USB core and DWC2 host hardware. It owns high-level host lifecycle (`dwc2_hcd_init()`, `dwc2_hcd_remove()`, `dwc2_core_init()`, host start/stop/connect/disconnect), normal buffer-DMA/slave transfer setup (`dwc2_hc_start_transfer()`), descriptor-DMA channel kick-off (`dwc2_hc_start_transfer_ddma()`), transaction selection/queueing, URB completion, and root-hub control requests.

## Important APIs and Data Structures

- `dwc2_hcd_init()` and `dwc2_hcd_remove()` allocate/register and unregister the Linux `usb_hcd`, host channels, workqueues, status buffers, DMA descriptor caches, and DWC2 host state.
- `dwc2_core_init()` performs common core setup: USB config bits, optional reset, PHY init, AHB config, OTG capability config, interrupt setup, and initial host/device mode state.
- `dwc2_core_host_init()` programs host-mode registers, descriptor-DMA enablement, FIFO sizing, FIFO flushing, host-channel reset, VBUS power, ACG, and host interrupts.
- `dwc2_hcd_start()`, `dwc2_hcd_stop()`, `dwc2_hcd_connect()`, and `dwc2_hcd_disconnect()` maintain root-port state flags and clean transfer/channel state around host-mode transitions.
- `_dwc2_hcd_urb_enqueue()`, `_dwc2_hcd_urb_dequeue()`, `_dwc2_hcd_endpoint_disable()`, `_dwc2_hcd_endpoint_reset()`, `_dwc2_hcd_irq()`, `_dwc2_hcd_hub_status_data()`, and `_dwc2_hcd_hub_control()` are Linux `hc_driver` callbacks in `dwc2_hc_driver`.
- `dwc2_hcd_select_transactions()` assigns scheduled QHs to free host channels; `dwc2_hcd_queue_transactions()` pushes assigned transactions into hardware.
- `dwc2_hc_init()`, `dwc2_hc_halt()`, `dwc2_hc_cleanup()`, `dwc2_hc_start_transfer()`, `dwc2_hc_continue_transfer()`, and `dwc2_hc_start_transfer_ddma()` program individual DWC2 host-channel registers.
- `dwc2_host_complete()` copies completion state back to the Linux URB, frees the DWC2 URB wrapper, unlinks the URB from the endpoint, and calls `usb_hcd_giveback_urb()`.
- `dwc2_hcd_hub_control()` implements root-hub class requests for one downstream port and maps Linux hub feature operations to `HPRT0`, power, reset, suspend, L1, and status-change flags.
- `dwc2_backup_host_registers()`, `dwc2_restore_host_registers()`, `dwc2_host_enter_hibernation()`, `dwc2_host_exit_hibernation()`, `dwc2_host_enter_partial_power_down()`, `dwc2_host_exit_partial_power_down()`, `dwc2_host_enter_clock_gating()`, and `dwc2_host_exit_clock_gating()` preserve and restore host state through low-power modes.

Key state is mostly stored in `struct dwc2_hsotg` from `core.h`, plus host-specific structures declared in `hcd.h`: `struct dwc2_host_chan`, `struct dwc2_qh`, `struct dwc2_qtd`, `struct dwc2_hcd_urb`, and `struct dwc2_tt`.

## Control Flow

Initialization starts with `dwc2_hcd_init()`: it checks USB availability, configures DMA masks, optionally enables HCD DMA flags, creates the `usb_hcd`, initializes the DWC2 core, creates host work/timer objects, initializes schedule lists and host-channel descriptors, allocates the status buffer and caches, registers the HCD via `usb_add_hcd()`, and enables global interrupts. The HCD `.start` callback eventually calls `_dwc2_hcd_start()`, which runs `dwc2_hcd_reinit()` and `dwc2_core_host_init()` when in host mode.

URB submission flows through `_dwc2_hcd_urb_enqueue()`. It exits low-power states if needed, maps Linux pipe metadata into a `dwc2_hcd_urb`, creates or reuses an endpoint QH, allocates a QTD, links the URB to the USB core endpoint, calls `dwc2_hcd_urb_enqueue()`, and optionally accounts bandwidth. `dwc2_hcd_urb_enqueue()` initializes the QTD, adds it to the QH via queue-layer helpers, and, when SOF-driven scheduling is not already active, selects and queues transactions immediately.

Scheduling has two stages. `dwc2_hcd_select_transactions()` walks periodic-ready QHs first, then non-periodic-inactive QHs, assigning each to a free `dwc2_host_chan` with `dwc2_assign_and_init_hc()`. That helper copies endpoint, speed, PID, split, buffer, DMA, descriptor-list, and transfer-phase state into the channel and calls `dwc2_hc_init()` to program `HCCHAR`, `HCSPLT`, and interrupt masks. `dwc2_hcd_queue_transactions()` then calls periodic and/or non-periodic queue processors, which inspect FIFO/request-queue availability and invoke `dwc2_queue_transaction()`.

Transfer start depends on mode. In slave/buffer-DMA mode, `dwc2_hc_start_transfer()` programs `HCTSIZ`, optional `HCDMA`, split enable, odd/even frame, `HCCHAR.CHENA`, and for slave OUT transfers writes the first packet to `HCFIFO`. Descriptor-DMA mode uses `dwc2_hc_start_transfer_ddma()` to program PID, descriptor count, schedule info, descriptor-list DMA address, and channel enable; the descriptor list itself is built in `hcd_ddma.c`.

Cancellation and shutdown paths carefully separate software schedule state from possibly active hardware. `_dwc2_hcd_urb_dequeue()` checks USB unlink rules, calls `dwc2_hcd_urb_dequeue()` to halt an in-process channel if still connected, unlinks and frees the DWC2 wrapper, then gives the URB back with the requested status. Disconnect disables host transfer interrupts, kills all scheduled URBs, cleans channels if still in host mode, marks root-port status changes, and performs an extra reconnect check against `HPRT0`.

Root-hub control is handled synchronously in `dwc2_hcd_hub_control()`. It synthesizes a one-port hub descriptor, returns port status from internal flags plus `HPRT0`, controls power and reset through `HPRT0`, delegates suspend/resume to `dwc2_port_suspend()` and `dwc2_port_resume()`, and enables descriptor-DMA-for-FS connections when configured.

Low-power transitions save global/host registers, program `HPRT0`, `PCGCTL`, and `GPWRDN`, set `lx_state` and suspension flags, and restore state on wake/reset/resume. URB enqueue and port reset paths contain wake-from-low-power hooks so transfers do not start while the core is gated or powered down.

## Dependencies

This file depends on Linux kernel USB, DMA, platform, regulator, workqueue, timer, PHY, and spinlock APIs through included kernel headers. It uses the Linux host-controller framework (`struct usb_hcd`, `struct hc_driver`, `usb_add_hcd()`, `usb_hcd_link_urb_to_ep()`, `usb_hcd_giveback_urb()`, hub request constants, URB flags, and bandwidth counters).

Local dependencies are `core.h` for DWC2 core state, register helpers, register offsets/masks, hardware parameters, low-power helpers, and mode helpers, and `hcd.h` for host structures, queue helpers, descriptor-DMA declarations, frame helpers, and host APIs. Functions declared in other DWC2 files are required for interrupt handling, QH/QTD scheduling, data-toggle save, PHY/core reset, global register backup/restore, and gadget clock-gating exit.

Hardware dependencies are DWC2 host registers such as `GINTMSK`, `GINTSTS`, `GAHBCFG`, `GUSBCFG`, `GRXFSIZ`, `GNPTXFSIZ`, `HPTXFSIZ`, `HCFG`, `HFIR`, `HFNUM`, `HPRT0`, `HAINTMSK`, `HCCHAR`, `HCSPLT`, `HCTSIZ`, `HCINT`, `HCINTMSK`, `HCDMA`, `PCGCTL`, and `GPWRDN`.

## Integration Points

- Linux USB core enters through `dwc2_hc_driver`; this file provides most host callbacks and maps them to DWC2 internals.
- `hcd_queue.c` supplies QH/QTD creation, schedule insertion/removal, deactivation, and data-toggle save used throughout enqueue, dequeue, completion, and scheduler paths.
- `hcd_intr.c` calls `dwc2_hcd_select_transactions()`, `dwc2_hcd_queue_transactions()`, `dwc2_hc_halt()`, `dwc2_hc_cleanup()`, `dwc2_host_complete()`, and descriptor-DMA completion helpers during interrupt processing.
- `hcd_ddma.c` supplies descriptor-DMA QH setup, start, and completion; `hcd.c` chooses descriptor-DMA mode and invokes `dwc2_hcd_start_xfer_ddma()` through `dwc2_queue_transaction()`.
- Platform/device-tree integration appears in resource lookup, DMA mask setup, wakeup enablement, `of_usb_host_tpl_support()`, regulator-backed VBUS control, and optional OTG transceiver host registration.
- Power-management integration uses host/global register backups and low-power flags shared with core and gadget code.

## Risks

- Channel state is shared between interrupt handlers, workqueue paths, dequeue, endpoint-disable, disconnect, and descriptor-DMA release; most routines require `hsotg->lock`, and missing the lock can corrupt lists or use freed QH/QTD state.
- Halt and dequeue paths intentionally mask interrupts and preserve only channel-halted handling; regressions can cause callbacks to touch already-freed QTD/QH state.
- DMA alignment is subtle: unaligned URB buffers are copied into temporary aligned buffers, split IN DMA may use QH alignment buffers, and code warns on assumptions for non-split DMA alignment.
- FIFO sizing and dynamic FIFO programming rely on hardware limits. The fallback allocation algorithm can still log invalid FIFO sizes rather than fully recovering.
- Split, periodic, and high-bandwidth scheduling depend on frame math and FIFO/request-queue availability. Off-by-one frame decisions can produce missed periodic service or frame overrun.
- Descriptor-DMA mode is conditionally disabled based on hardware revision and op mode; paths must continue to work after falling back to buffer DMA.
- Root-hub status is partly software flags and partly `HPRT0`; mode switches to device mode prevent register reads and require careful synthesized status.
- Low-power exit paths have fixed delays and register restore ordering. Starting transfers before full restore can cause mode mismatch or stale register state.

## Test and Build Signals

Useful build signals are a kernel build with `CONFIG_USB_DWC2_HOST` or OTG host support enabled, both with and without `CONFIG_USB_DWC2_DEBUG_PERIODIC`, plus builds with descriptor DMA, DMA disabled, and missed-SOF tracking configurations. Compile coverage should catch API mismatches in the `hc_driver` table and structure fields from `hcd.h` and `core.h`.

Runtime signals include successful `usb_add_hcd()` registration, root-hub enumeration, port power/reset/connect status changes, control transfers during device enumeration, bulk and interrupt traffic, isochronous URBs, disconnect cleanup without leaked or double-freed QH/QTD/channel state, and suspend/resume or hibernation/partial-power-down recovery. Debug logs from `dwc2_hcd_dump_state()`, channel masks, FIFO status, and host register backup/restore paths are direct observability points.
