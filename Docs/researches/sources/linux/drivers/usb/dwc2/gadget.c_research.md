# Research: sources/linux/drivers/usb/dwc2/gadget.c

## Purpose

`gadget.c` implements the device-side USB gadget controller logic for the Synopsys DesignWare USB2 `dwc2` core. It exposes the Linux USB gadget and endpoint operations, initializes device-mode hardware state, services device-mode interrupts, manages endpoint request queues, and handles EP0 control transfers, FIFO/PIO transfers, buffer DMA, descriptor DMA, isochronous scheduling, suspend/resume, partial power-down, clock-gating, and hibernation transitions.

This file is the gadget-facing half of the controller driver: composite/function gadget drivers interact with it through `struct usb_gadget_ops` and `struct usb_ep_ops`, while this code translates those callbacks into `dwc2` register programming and interrupt-driven request completion.

## Important APIs and Data Structures

- `struct dwc2_hsotg` is the controller-wide state. This file uses its endpoint arrays (`eps_in`, `eps_out`), `gadget`, `driver`, `lock`, FIFO configuration, power-management flags, DMA parameters, EP0 buffers, descriptor chains, backup register snapshots, and hardware parameter fields.
- `struct dwc2_hsotg_ep` is the per-endpoint state. It wraps `struct usb_ep`, tracks endpoint index/direction, queued requests, active request, max packet/mult count, FIFO assignment, halt/wedge state, periodic/isochronous state, target frame scheduling, and descriptor-DMA chain pointers.
- `struct dwc2_hsotg_req` wraps `struct usb_request`, adding a queue node and saved original buffer pointer for DMA bounce-buffer handling.
- `struct dwc2_dma_desc` descriptor chains are used when `hsotg->params.g_dma_desc` is enabled. EP0 gets dedicated setup/control descriptor slots, while non-control endpoints allocate descriptor chains at endpoint enable time.
- `dwc2_hsotg_ep_ops` wires the controller into the gadget endpoint API: `enable`, `disable`, `alloc_request`, `free_request`, `queue`, `dequeue`, `set_halt`, and `set_wedge`.
- `dwc2_hsotg_gadget_ops` wires the controller into the gadget API: `get_frame`, `set_selfpowered`, `udc_start`, `udc_stop`, `pullup`, `udc_set_speed`, `vbus_session`, and `vbus_draw`.
- Exported or externally visible helpers include `dwc2_gadget_init`, `dwc2_hsotg_remove`, `dwc2_hsotg_disconnect`, `dwc2_hsotg_core_init_disconnected`, `dwc2_hsotg_core_connect`, `dwc2_hsotg_core_disconnect`, FIFO sizing helpers, LPM/reference-clock helpers, register backup/restore helpers, and device power-state entry/exit helpers.

## Control Flow

Initialization starts at `dwc2_gadget_init()`. It configures gadget speed/capability fields, reads hardware endpoint configuration with `dwc2_hsotg_hw_cfg()`, allocates EP0 buffers and optional descriptor-DMA control chains, requests the shared IRQ using `dwc2_hsotg_irq()`, allocates the persistent EP0 setup request, initializes all discovered endpoints with `dwc2_hsotg_initep()`, and assigns gadget/endpoint operation tables.

When a gadget driver binds, `dwc2_hsotg_udc_start()` stores the gadget driver, enables low-level hardware for peripheral-only mode, connects the USB PHY peripheral pointer, initializes device registers if already in device mode, and advertises scatter-gather support when descriptor DMA is active. `dwc2_hsotg_pullup()` and `dwc2_hsotg_vbus_session()` drive soft-connect/soft-disconnect and device-mode core initialization.

Device core setup is centralized in `dwc2_hsotg_core_init_disconnected()`. It kills EP0 requests, optionally soft-resets or disables non-control endpoints, configures device speed, FIFO memory, interrupt masks, DMA/DDMA mode, endpoint interrupt masks, LPM, service interval support, EP0 register state, global NAK clearing, and finally queues an EP0 setup request.

Endpoint configuration begins through `dwc2_hsotg_ep_enable()`. It validates direction/type constraints, allocates descriptor chains when needed, programs endpoint type and max packet size, marks endpoints active, assigns dedicated TX FIFOs for IN endpoints when available, initializes isochronous scheduling fields and interrupt masks, then unmasks endpoint interrupts. Disable/dequeue/halt paths stop active transfers with `dwc2_hsotg_ep_stop_xfr()`, kill queued requests, clear FIFO ownership, or manipulate `DXEPCTL_STALL`, NAK, and data PID state.

Request submission enters `dwc2_hsotg_ep_queue_lock()` and `dwc2_hsotg_ep_queue()`. The code rejects requests while suspended, validates isochronous lengths, handles unaligned DMA bounce buffers, maps DMA, selects the right EP0 descriptor chain for DDMA, appends the request to the endpoint queue, and starts the first request immediately for most endpoints. Isochronous transfers schedule around `target_frame`, and DDMA isochronous transfers fill a descriptor ring that is later started from NAK or OUT-token synchronization interrupts.

`dwc2_hsotg_start_req()` programs one transfer chunk. It computes transfer length and packet count under hardware/register or descriptor-chain limits, manages ZLP policy, fills DDMA descriptors or writes `DIEPTSIZ`/`DOEPTSIZ` and DMA address registers, applies isochronous frame selection, enables the endpoint, writes initial PIO IN data if DMA is not used, and unmasks endpoint interrupts.

Completion is interrupt-driven. `dwc2_hsotg_irq()` filters device-mode interrupts, handles reset/enumeration, dispatches IN/OUT endpoint interrupts via `dwc2_hsotg_epint()`, services FIFO-empty and RX FIFO events, processes incomplete isochronous conditions, and retries while FIFO status bits remain active. Endpoint interrupts complete IN transfers via `dwc2_hsotg_complete_in()`, complete OUT transfers via `dwc2_hsotg_handle_outdone()`, process setup packets, handle endpoint disabled/NAK/BNA/OUT-token-disabled events, and manage DDMA isochronous completions.

EP0 control flow uses a persistent setup request queued by `dwc2_hsotg_enqueue_setup()`. Setup completion calls `dwc2_hsotg_process_control()`, which determines the EP0 phase, handles standard `SET_ADDRESS`, `GET_STATUS`, `SET_FEATURE`, and `CLEAR_FEATURE` requests internally where possible, or delegates to `driver->setup()`. Status stages are generated with `dwc2_hsotg_ep0_zlp()` or small internal replies from `dwc2_hsotg_send_reply()`. Invalid or rejected control requests stall EP0.

Power-management flow backs up and restores device registers with `dwc2_backup_device_registers()` and `dwc2_restore_device_registers()`, combined with global register backup in `dwc2_gadget_backup_critical_registers()` and `dwc2_gadget_restore_critical_registers()`. Hibernation, partial power-down, and clock-gating functions program `GPWRDN` or `PCGCTL`, update `lx_state`, and restore controller state on exit.

## Dependencies

- Linux USB gadget core: `struct usb_gadget`, `struct usb_ep`, `struct usb_request`, endpoint descriptors, composite-driver setup callbacks, `usb_gadget_map_request()`, `usb_gadget_unmap_request()`, `usb_gadget_giveback_request()`, `usb_add_gadget_udc()`/`usb_del_gadget_udc()` integration through the wider driver, gadget state helpers, and USB chapter 9 constants.
- Linux kernel infrastructure: spinlocks, IRQ handling, DMA coherent allocation, DMA mapping/scatterlist APIs, device-managed allocation, delays, list handling, logging, and power/PHY helpers.
- Local `dwc2` core headers: `core.h` and `hw.h` provide `struct dwc2_hsotg`, parameter/hardware structures, register offsets, bit masks, register accessors, low-level hardware/PHY helpers, reset helpers, global register backup/restore, FIFO flush helpers, and mode/power helpers.
- Hardware register state: the code is tightly coupled to `DIEPCTL`, `DOEPCTL`, `DIEPTSIZ`, `DOEPTSIZ`, `DIEPDMA`, `DOEPDMA`, `DAINT`, `DAINTMSK`, `GINTSTS`, `GINTMSK`, `GINTSTS2`, `GINTMSK2`, `DCTL`, `DCFG`, FIFO sizing registers, `PCGCTL`, `GPWRDN`, and descriptor DMA status fields.
- Build selection is through the surrounding DWC2 driver build. `sources/linux/drivers/usb/dwc2/Makefile` builds `gadget.o` as part of `dwc2-y` when `CONFIG_USB_DWC2_PERIPHERAL` or `CONFIG_USB_DWC2_DUAL_ROLE` is enabled.

## Integration Points

- Gadget-driver binding: `dwc2_hsotg_udc_start()` and `dwc2_hsotg_udc_stop()` are invoked by the USB gadget core when a gadget function/composite driver binds or unbinds.
- Endpoint API: gadget functions call endpoint operations through `dwc2_hsotg_ep_ops`; this file owns queueing, transfer start, cancellation, halt/wedge behavior, and request giveback for those calls.
- EP0 setup delegation: class/vendor-specific requests and unhandled standard requests flow to `hsotg->driver->setup()`, with delayed status tracked by `hsotg->delayed_status`.
- Interrupt handling: `dwc2_gadget_init()` registers `dwc2_hsotg_irq()` as the device interrupt handler. The handler shares global DWC2 interrupt state with the host/OTG side but returns `IRQ_NONE` unless the core is in device mode.
- Core/role management: `dwc2_hsotg_core_connect()`, `dwc2_hsotg_core_disconnect()`, `dwc2_hsotg_vbus_session()`, and `dwc2_hsotg_pullup()` coordinate with OTG role state, B-session validity, soft-disconnect, and PHY peripheral registration.
- Power management: suspend/resume and low-power helpers integrate with broader DWC2 power paths through shared `lx_state`, `in_ppd`, `hibernated`, global register backup, clock gating, and wakeup signaling.
- Hardware capability discovery: endpoint allocation and FIFO behavior depend on `hsotg->hw_params` fields populated by other DWC2 core code before gadget initialization.

## Risks

- Interrupt and request state are highly timing-sensitive. Many operations happen under `hsotg->lock`, but request completion intentionally drops the lock around `usb_gadget_giveback_request()`, so requeue/reentrancy behavior must be preserved.
- EP0 state is shared across setup, data, status, descriptor-DMA, and stall paths. Incorrect `ep0_state`, `dir_in`, delayed-status, or descriptor-chain selection can break enumeration or control transfers.
- DMA modes have separate semantics. PIO reads RX FIFO events, buffer DMA ignores RX FIFO payloads and relies on transfer-complete interrupts, and descriptor DMA parses hardware-owned descriptor status. A change that assumes one mode can regress another.
- Unaligned DMA buffers are handled with bounce buffers. Error exits after bounce allocation or DMA mapping need careful cleanup to avoid buffer leaks or stale `req->buf` pointers.
- Isochronous scheduling depends on frame-number wraparound, service interval mode, NAK/OUT-token synchronization, and target-frame expiration. Off-by-one errors can silently drop transfers or complete requests with `-ENODATA`.
- FIFO allocation is constrained by hardware mode. Dedicated FIFO assignment uses `fifo_map`, configured FIFO depths, and endpoint max packet/mult values; leaks or wrong flushes can block later endpoint enables.
- Halt and disable behavior depends on global and endpoint NAK effects. OUT endpoint halt is deferred through `GOUTNAKEFF`, while IN halt may disable active endpoints and flush FIFOs.
- Register backup/restore paths mutate saved PID bits and patch DDMA addresses for enabled endpoints. These paths are fragile across hibernation/partial-power transitions and require hardware-aware validation.

## Test and Build Signals

- Build signal: compile the DWC2 driver with gadget support enabled, such as `CONFIG_USB_DWC2_PERIPHERAL=y/m` or `CONFIG_USB_DWC2_DUAL_ROLE=y/m`. The surrounding Makefile includes `gadget.o` in the DWC2 core object for those configurations.
- Compile coverage should include PIO, DMA, and descriptor-DMA configuration variants because `using_dma()` and `using_desc_dma()` gate large independent code paths.
- Runtime smoke signal: bind a simple gadget function, enable pullup/VBUS session, observe successful enumeration, `EnumDone`, EP0 setup queuing, `SET_ADDRESS`, and subsequent configuration requests.
- Endpoint behavior signal: exercise bulk/interrupt IN and OUT transfers, request dequeue, endpoint stall/clear halt, and ZLP handling for requests with `req->zero`.
- Isochronous signal: test both IN and OUT isochronous endpoints, especially DDMA mode, service interval mode, target-frame expiration, and incomplete isochronous interrupts.
- Power-management signal: suspend/resume, clock-gating, partial power-down, and hibernation tests should confirm register backup/restore, remote wakeup, reset wake, and request shutdown behavior.
- Diagnostics are primarily kernel logs from `dev_dbg`, `dev_info`, `dev_warn`, and `dev_err`, plus register dumps when compiled with `DEBUG`.
