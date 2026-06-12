# Research: sources/linux/drivers/usb/gadget/udc/cdns2/cdns2-ep0.c

## Purpose
This file implements endpoint zero handling for the Cadence USBHS gadget driver. It processes setup packets, standard USB control requests, EP0 stalls/status stages, EP0 DMA enqueue, EP0 interrupts, delayed status completion, and EP0-specific usb_ep operations.

## Important APIs and Data Structures
Externally visible functions are `cdns2_pending_setup_status_handler()`, `cdns2_handle_setup_packet()`, `cdns2_handle_ep0_interrupt()`, `cdns2_ep0_config()`, and `cdns2_init_ep0()`. Important local helpers include `cdns2_ep0_enqueue()`, `cdns2_ep0_delegate_req()`, `cdns2_ep0_stall()`, `cdns2_status_stage()`, `cdns2_ep0_std_request()`, and feature/status request handlers.

State is carried by `struct cdns2_device`, `struct cdns2_endpoint`, `struct cdns2_request`, `struct cdns2_ring`, `struct usb_ctrlrequest`, and the shared EP0 request buffer `pdev->ep0_preq`.

## Control Flow
Setup handling clears the setup-change indicator, reads eight setup bytes, detects overwritten setup packets, rejects unattached state, clears EP0 stall state, cancels pending EP0 requests, sets EP0 stage based on `wLength`, updates direction, reconciles hardware-auto-handled SET_ADDRESS via `fnaddr`, and handles standard requests internally or delegates to the gadget driver.

EP0 queueing handles two cases: status-stage requests for SET_CONFIGURATION, which complete in software through a workqueue because there is no completion interrupt, and data-stage requests, which are DMA-mapped and enqueued to EP0 TRBs. `cdns2_ep0_enqueue()` writes one or two TRBs for normal or ZLP transfers, selects EP0 direction, programs transfer address, and rings the DMA doorbell.

EP0 interrupts select the direction, acknowledge DMA status, process pending software status completion, and complete data transfers on IOC/ISP by giving back the pending request and issuing the status stage.

## Dependencies
The file depends on `cdns2-gadget.h`, `cdns2-trace.h`, Linux composite USB helpers, unaligned helpers, DMA mapping via functions implemented in `cdns2-gadget.c`, and register bit definitions from local headers.

## Integration Points
`cdns2-gadget.c` calls `cdns2_init_ep0()` during endpoint initialization, `cdns2_ep0_config()` during gadget config/reset, `cdns2_handle_setup_packet()` from USB IRQ handling, and `cdns2_handle_ep0_interrupt()` from DMA endpoint interrupt dispatch. Gadget drivers interact through the EP0 `usb_ep_ops` and their `setup()` callbacks.

## Risks
SET_ADDRESS can be acknowledged automatically by hardware, so software state must be reconciled from `fnaddr`. Setup packets can change while being read and are intentionally ignored for later handling. Status-stage completion is software-scheduled and guarded by `status_completion_no_call`. EP0 supports only one pending request; additional requests return busy. Stall behavior differs depending on setup/data stage and pending request state.

## Test and Build Signals
Runtime signals include tracepoints for setup requests, EP0 IRQs, queued TRBs, status-stage transitions, and device-state changes. Functional tests should cover SET_ADDRESS, SET_CONFIGURATION, GET_STATUS, SET/CLEAR_FEATURE, delayed status, ZLP data stage, and setup override races.
