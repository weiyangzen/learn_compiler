# Research: sources/linux/drivers/usb/dwc3/gadget.h

## Purpose
This header defines the DWC3 gadget-side helper macros, inline list/state helpers, and cross-file prototypes needed by the gadget and EP0 implementations. It is the shared contract for endpoint configuration commands, request state movement, transfer-index tracking, and safe DCTL updates.

## Important APIs/Data Structures
- `to_dwc3_ep()` and `gadget_to_dwc()` map generic USB gadget framework objects back to DWC3-private state.
- DEPCFG and DEPXFERCFG macros encode endpoint type, max packet, FIFO, burst, stream capability, interval, logical endpoint number, and configuration action.
- `next_request()`, `dwc3_gadget_move_started_request()`, and `dwc3_gadget_move_cancelled_request()` manipulate `struct dwc3_request` list membership and request status.
- Prototypes expose EP0 handling (`dwc3_ep0_interrupt()`, `dwc3_ep0_out_start()`, `dwc3_ep0_stall_and_restart()`, `dwc3_gadget_ep0_queue()`), request completion, generic halt handling, transfer stop, and endpoint resource reset.
- `dwc3_gadget_ep_get_transfer_index()` reads the hardware-assigned resource index after STARTTRANSFER.
- `dwc3_gadget_dctl_write_safe()` masks link-state-change request bits during DCTL read-modify-write sequences.

## Control Flow
The header itself has no runtime flow, but its inline helpers are on hot paths. Requests move from pending to started when a TRB is first assigned, and move to cancelled when dequeue, stall, disconnect, or stop-transfer paths need deferred cleanup. Endpoint command setup code uses the DEPCFG macros before issuing hardware commands from `gadget.c`. DCTL writers use the safe helper whenever they are modifying DCTL fields unrelated to link-state changes.

## Dependencies
The header includes Linux list and gadget headers plus DWC3 `io.h`, which pulls in traced register access. It assumes definitions of `struct dwc3`, `struct dwc3_ep`, `struct dwc3_request`, endpoint/request status constants, and DWC3 register macros from surrounding DWC3 headers.

## Integration Points
- Used by `gadget.c` and the EP0 implementation to share endpoint and request mechanics.
- Bridges generic `struct usb_ep` and `struct usb_gadget` objects to DWC3-private objects.
- Provides command encoding that must match Synopsys DWC3 hardware register definitions.

## Risks
- Inline list movement assumes the caller holds the controller lock; using these helpers unlocked would corrupt request lists.
- `dwc3_gadget_dctl_write_safe()` intentionally clears ULSTCHNGREQ bits; callers that meant to request a link-state transition must not use it.
- Endpoint config bit encodings are low-level ABI to hardware; wrong shifts or action values break endpoint setup.

## Test/Build Signals
- Build failures here usually surface across gadget and EP0 compilation because the header is central.
- Runtime validation is indirect: correct endpoint enablement, request movement, stall handling, and DCTL updates in gadget enumeration and transfer tests.
