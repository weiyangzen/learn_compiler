# Research: sources/linux/drivers/usb/dwc3/gadget.c

## Purpose
This file implements the DesignWare USB3 controller's USB gadget/device side. It connects the DWC3 hardware endpoint command model to the Linux USB gadget framework, including endpoint allocation, request queueing, TRB preparation, run/stop pullup handling, interrupt/event processing, link-state transitions, remote wakeup, suspend/resume, and gadget registration.

## Important APIs/Data Structures
- Public entry points exported to the DWC3 core/glue layer: `dwc3_gadget_init()`, `dwc3_gadget_exit()`, `dwc3_gadget_suspend()`, and `dwc3_gadget_resume()`.
- Gadget framework hooks are collected in `dwc3_gadget_ops`; endpoint operations are split between `dwc3_gadget_ep0_ops` for control endpoint zero and `dwc3_gadget_ep_ops` for non-control endpoints.
- `struct dwc3`, `struct dwc3_ep`, `struct dwc3_request`, `struct dwc3_trb`, and `struct dwc3_event_buffer` are the key runtime state carriers. Endpoint request state is tracked through `pending_list`, `started_list`, and `cancelled_list`.
- Hardware command helpers include `dwc3_send_gadget_generic_command()`, `dwc3_send_gadget_ep_cmd()`, `dwc3_gadget_start_config()`, `dwc3_stop_active_transfer()`, and `__dwc3_gadget_ep_set_halt()`.
- Request/TRB helpers include `dwc3_prepare_trbs()`, `dwc3_prepare_one_trb()`, `dwc3_gadget_ep_reclaim_completed_trb()`, and `dwc3_gadget_giveback()`.

## Control Flow
Initialization starts in `dwc3_gadget_init()`: it finds the gadget IRQ, allocates EP0 TRBs, setup and bounce buffers, creates a `usb_gadget`, initializes endpoints, registers the gadget with `usb_add_gadget()`, and sets max speed/rate. When a gadget function driver binds, `dwc3_gadget_start()` requests the threaded IRQ and stores the gadget driver.

Pullup control enters through `dwc3_gadget_pullup()`. Connect performs a core soft reset, sets up event buffers, starts EP0 OUT setup reception, enables device events, and calls `dwc3_gadget_run_stop()` with Run/Stop set. Disconnect stops active transfers, waits or forces EP0 back to setup phase, clears Run/Stop, disables EP0, and marks the gadget not attached.

For non-control endpoints, `dwc3_gadget_ep_enable()` configures endpoint type, max packet, burst, streams, transfer resources, TRB ring, and optionally starts a no-op transfer for bulk/interrupt endpoints. Queueing through `dwc3_gadget_ep_queue()` maps requests, links them to `pending_list`, prepares TRBs, then issues STARTTRANSFER or UPDATETRANSFER unless delayed by stall/end-transfer/isochronous timing. Completion events reclaim TRBs, update actual length/status, and give requests back to the function driver.

Interrupt handling is split: the top half copies hardware event-buffer contents into a cache and masks the event interrupt, while the threaded handler processes device and endpoint events under `dwc->lock`. Endpoint events dispatch to transfer-in-progress, transfer-complete, transfer-not-ready, command-complete, and stream-event handlers. Device events handle disconnect, reset, connect-done, wakeup, link status changes, and suspend.

## Dependencies
This file depends on Linux USB gadget APIs, DMA mapping, platform IRQ lookup, runtime PM, workqueues, spinlocks, and the DWC3 core register definitions from `core.h`. It uses `io.h` for traced register access and `gadget.h` for endpoint command macros plus EP0 prototypes. It calls EP0-specific functions implemented outside this file and tracepoints from `trace.h`.

## Integration Points
- Integrates upward with USB composite/function drivers through `usb_gadget_ops` and `usb_ep_ops`.
- Integrates downward with DWC3 hardware through DEPCMD/DGCMD/DCTL/DCFG/GEVNT registers and event buffers.
- Integrates with runtime/system PM through `pm_runtime_get/put`, runtime-suspend pending event handling, and `dwc3_gadget_suspend()/resume()`.
- Cooperates with DWC3 core mode management through `dwc3_enable_susphy()`, `dwc3_core_soft_reset()`, `dwc3_event_buffers_setup()`, and exported init/exit functions.

## Risks
- Many flows depend on exact endpoint flag ordering (`DWC3_EP_TRANSFER_STARTED`, `DWC3_EP_END_TRANSFER_PENDING`, `DWC3_EP_DELAY_STOP`, `DWC3_EP_DELAY_START`, stall/wedge flags); small changes can cause lost completions, double giveback, or stuck endpoints.
- TRB ring handling is sensitive to memory ordering. `wmb()` before HWO and event-cache barriers are required for hardware visibility.
- EP0 setup/data/status state interacts with ENDTRANSFER timing; setup packets can block command completion and require delayed stop handling.
- Isochronous scheduling has revision-specific frame-number workarounds and retry behavior; bus-expiry handling must preserve timing assumptions.
- Runtime PM and IRQ handling can race with pending events; the top half intentionally disables the IRQ and triggers runtime resume when suspended.

## Test/Build Signals
- Build coverage comes from compiling DWC3 gadget support with the USB gadget framework and the DWC3 core.
- Runtime signals include successful `usb_add_gadget()`, gadget function bind/unbind, enumeration at FS/HS/SS/SSP, transfer completion without timeouts, and tracepoints for commands/TRBs/events.
- Important exercise cases are control transfer setup/status recovery, endpoint stall/clear-stall, request dequeue, soft connect/disconnect, runtime suspend/resume, remote wakeup, isochronous endpoints, streams, and FIFO resizing configurations.
