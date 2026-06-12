# Research: sources/linux/drivers/usb/gadget/udc/bdc/bdc_ep.c

## Purpose
This file implements BDC endpoint management, request queueing, transfer-ring/BD-list construction, transfer status report handling, EP0 standard request processing, and USB endpoint operations for the gadget core.

## Important APIs and Data Structures
Externally visible functions include `bdc_notify_xfr()`, `bdc_ep_disable()`, `bdc_ep_enable()`, `bdc_free_ep()`, `bdc_xsf_ep0_setup_recv()`, `bdc_xsf_ep0_data_start()`, `bdc_xsf_ep0_status_start()`, `bdc_sr_xsf()`, and `bdc_init_ep()`. Internal machinery manipulates `struct bdc_ep`, `struct bdc_req`, `struct bd_list`, `struct bd_table`, `struct bdc_bd`, and `struct bd_transfer`.

The file defines USB endpoint operations through `bdc_gadget_ep_ops`: enable, disable, allocate/free request, queue, dequeue, and set_halt. EP0 state names mirror `enum bdc_ep0_state`.

## Control Flow
Endpoint enable allocates chained BD tables, configures hardware for non-EP0 endpoints, and marks endpoints enabled. Queueing maps requests for DMA, splits the request into one or more BDs, advances the software enqueue pointer around chain BDs, clears the stop-fetch bit on the first BD, and rings hardware with `bdc_notify_xfr()`.

Transfer status reports arrive through `bdc_sr_xsf()`. Successful or short completions update actual length, advance the hardware dequeue index, complete requests, and run EP0 completion state changes when the endpoint is EP0. EP0-specific XSF setup/data/status-start events store setup packets, handle standard requests internally where possible, delegate others to the gadget driver, manage delayed status, queue status/data/ZLP stages, and stall on errors.

Dequeue logic stops the endpoint, computes whether the target transfer is still pending, and either rewrites a BD as a chain descriptor or uses the BLA command to move the hardware dequeue pointer.

## Dependencies
This file depends on `bdc.h`, `bdc_ep.h`, `bdc_cmd.h`, `bdc_dbg.h`, Linux USB gadget/composite helpers, DMA mapping, DMA pools, lists, spinlocks, and endpoint descriptor helpers. Hardware commands from `bdc_cmd.c` are central to configuration, stop, stall, clear-stall, BLA, and address setting.

## Integration Points
The gadget framework enters through `struct usb_ep_ops`. `bdc_udc.c` dispatches XSF reports into `bdc_sr_xsf()` and EP0 handlers via function-pointer arrays initialized in `bdc_core.c`. Command helpers perform hardware-side state transitions. Request completions call back gadget drivers through `usb_gadget_giveback_request()`.

## Risks
Ring accounting is intricate because chain BDs are not usable data BDs and both enqueue/dequeue indices wrap. Multi-BD short transfers require special handling and can generate extra status reports. EP0 state transitions are sensitive to delayed status, ZLP, SET_ADDRESS, test mode, and host-driven status start ordering. Dequeue modifies live descriptors and depends on correct hardware dequeue reads. Several paths assume endpoint pointers are valid after decoding endpoint numbers from status reports or setup `wIndex`.

## Test and Build Signals
Build signals include consistency with `bdc_ep.h` and command prototypes. Runtime signals include successful endpoint enumeration, stable request completion under bulk/interrupt/isochronous loads, correct standard-control behavior, no "xsf for ep not enabled" or "BD not found" warnings, and no stalled EP0 state after normal requests.
