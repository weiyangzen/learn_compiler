# Research: sources/linux/drivers/usb/cdns3/cdns3-ep0.c

## Purpose
This file implements Cadence CDNS3 endpoint-zero handling for USB control transfers, including setup packet reception, standard request processing, data/status stages, EP0 request queueing, and EP0 interrupt handling.

## Important APIs and Data Structures
The exported or cross-file APIs are `cdns3_init_ep0()`, `cdns3_ep0_config()`, `cdns3_check_ep0_interrupt_proceed()`, `cdns3_pending_setup_status_handler()`, and `cdns3_gadget_ep_set_wedge()`. It uses `struct cdns3_device`, `struct cdns3_endpoint`, `struct cdns3_trb`, `struct usb_ctrlrequest`, and the static EP0 descriptor `cdns3_gadget_ep0_desc`. EP0 state is tracked through `ep0_stage`, `ep0_data_dir`, `wait_for_setup`, `setup_pending`, `pending_status_request`, and `status_completion_no_call`.

## Control Flow
`cdns3_ep0_config()` sets max packet size according to current speed, configures EP0 OUT and IN registers, enables setup/TRB error interrupts, and disables U1/U2 until allowed. Setup handling arms a DMA transfer into `setup_buf`; when IOC confirms setup arrival, `cdns3_ep0_setup_phase()` dispatches standard requests internally or delegates to the gadget driver. Data-stage queueing maps the USB request, programs one or two TRBs for optional ZLP, rings DRDY/ERDY, and completion returns the request before rearming setup. SET_CONFIGURATION status handling configures claimed endpoints, sets hardware configuration, and completes the status request through a workqueue because no hardware completion interrupt is expected.

## Dependencies
The file depends on CDNS3 gadget structures and helpers from `cdns3-gadget.h`, tracepoints from `cdns3-trace.h`, USB composite/gadget APIs, DMA mapping by device, endpoint register definitions, and polling helpers for configuration status.

## Integration Points
EP0 is initialized from `cdns3_init_eps()` in `cdns3-gadget.c` and its ops are installed as `gadget.ep0`. Non-control endpoint stall helpers are called for endpoint-feature requests. The gadget driver's `setup()` callback handles class/vendor requests and delegated standard cases. The threaded gadget IRQ path calls `cdns3_check_ep0_interrupt_proceed()` for EP0 IN and OUT bits.

## Risks
Control transfers are stateful and races with a new SETUP packet are explicitly checked. Deferred SET_CONFIGURATION status relies on software completion ordering after hardware configuration. EP0 only supports one pending request at a time. Incorrect direction selection or failure to rearm setup after DESCMIS can stall enumeration. Standard feature handling must preserve USB state-machine rules for address, configuration, U1/U2, remote wakeup, and test mode.

## Test and Build Signals
Build signals require `USB_CDNS3_GADGET` so this file is linked into `cdns3`. Runtime validation includes successful enumeration, SET_ADDRESS, SET_CONFIGURATION, GET_STATUS, SET/CLEAR_FEATURE for device and endpoint recipients, class/vendor setup delegation, delayed-status gadget functions, EP0 ZLP handling, and recovery when a new SETUP cancels an in-flight EP0 request.
