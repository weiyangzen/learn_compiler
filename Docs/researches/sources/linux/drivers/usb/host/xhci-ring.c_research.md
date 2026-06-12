# Research: sources/linux/drivers/usb/host/xhci-ring.c

## Purpose

`xhci-ring.c` implements xHCI ring mechanics: command ring queueing and timeout recovery, endpoint transfer ring queueing, event ring interrupt handling, transfer completion, TD cancellation, endpoint halt recovery, and URB giveback.

## Important APIs/Data Structures

- Ring primitives operate on `struct xhci_ring`, `struct xhci_segment`, and `union xhci_trb`.
- Transfer bookkeeping uses `struct xhci_td`, `struct urb_priv`, `struct urb`, `struct xhci_virt_device`, and `struct xhci_virt_ep`.
- Command bookkeeping uses `struct xhci_command`, `xhci->cmd_list`, `xhci->current_cmd`, and `xhci->cmd_timer`.
- Public queueing APIs include `xhci_queue_ctrl_tx()`, `xhci_queue_bulk_tx()`, `xhci_queue_intr_tx()`, `xhci_queue_isoc_tx_prepare()`, and command helpers such as `xhci_queue_address_device()`, `xhci_queue_configure_endpoint()`, `xhci_queue_stop_endpoint()`, and `xhci_queue_reset_ep()`.
- Interrupt/event APIs include `xhci_irq()`, `xhci_msi_irq()`, `xhci_update_erst_dequeue()`, and `xhci_skip_sec_intr_events()`.
- Cancellation/recovery APIs include `xhci_process_cancelled_tds()`, `xhci_handle_command_timeout()`, and `xhci_hc_died()`.

## Control Flow

Queueing starts by validating ring space with `prepare_ring()` and linking the URB to an endpoint TD list with `prepare_transfer()`. Control, bulk, interrupt, and isochronous paths translate URB buffers into TRBs, manage chain/IOC/ISP/IDT/TD-size fields, defer the first cycle-bit handoff until the TD is complete, then ring the endpoint doorbell. Command helpers enqueue command TRBs on the command ring, start the command timeout timer for the head command, and ring the host doorbell.

Interrupt handling enters through `xhci_irq()` or `xhci_msi_irq()`, checks USBSTS, clears interrupt status, and processes OS-owned event TRBs. Event dispatch handles command completions, transfer completions, port status changes, device notifications, and vendor events. Transfer events map DMA addresses back to rings/TRBs, update URB lengths and per-frame isochronous status, handle short/error/stopped cases, recover halted endpoints, and give URBs back when all TDs complete. Command completion dispatches command-specific handlers and advances the command ring.

Cancellation stops or invalidates TDs by converting TRBs to no-ops when safe or issuing Set TR Dequeue Pointer when hardware may have cached a cancelled TD. Endpoint halt recovery queues Reset Endpoint and then cleans or restarts pending rings. Command timeout aborts or restarts the command ring, and fatal host failure completes pending commands/URBs with shutdown status.

## Dependencies

The file depends on generic xHCI register, TRB, ring, endpoint, command, and quirk definitions from `xhci.h`; tracepoints from `xhci-trace.h`; Linux scatterlist, DMA mapping, jiffies, workqueue, spinlock, completion, and USB core URB/HCD APIs. It also uses port-state macros from the xHCI header stack.

## Integration Points

The HCD core calls these queueing functions from URB submission paths and command helpers from device/endpoint configuration logic. PCI and platform bus glue install `xhci_irq` or `xhci_msi_irq` as interrupt handlers. Hub code is notified through port-status event handling and root-hub polling. Quirk bits set by bus/platform drivers alter behavior for MediaTek TD size, Etron/ASMedia spurious events, AMD PLL handling, Cadence stream context cleanup, Intel BEI avoidance, and other hardware differences.

## Risks

Ring cycle-state rules are correctness-critical: early cycle-bit handoff can expose incomplete TDs, while wrong link TRB handling can corrupt producer/consumer state. Event DMA-to-TRB matching must handle wrapped segmented rings and streams. Cancellation is race-prone because hardware may be executing or caching a TD while software converts it to no-op. Error handling mixes xHCI endpoint halt state, USB device-side stalls, TT buffer clearing, and URB status reporting. Isochronous scheduling has timing windows around frame IDs, missed service errors, and event moderation. Host-death paths must give back URBs without deadlocking USB core users.

## Test/Build Signals

Build coverage is required for the xHCI core. Runtime signals include successful enumeration/configuration commands, stable bulk/control/interrupt/isochronous transfers, no command timeout under normal operation, correct URB status on stalls/short packets/errors, working unlink/cancel paths, root-hub port events reaching USB core, and suspend/resume without unhandled event-ring or command-ring errors.
