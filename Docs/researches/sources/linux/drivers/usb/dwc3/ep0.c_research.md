# Research: sources/linux/drivers/usb/dwc3/ep0.c

## Purpose
`ep0.c` implements DWC3 gadget endpoint zero control-transfer handling. It manages SETUP, DATA, and STATUS phases, queues EP0 requests, handles standard USB requests, delegates class/vendor requests to gadget drivers, stalls/restarts EP0, and reacts to DWC3 endpoint events.

## Important APIs/data structures
The file operates on `struct dwc3`, `struct dwc3_ep`, `struct dwc3_request`, DWC3 TRBs, and `struct usb_ctrlrequest`. Public entry points include `dwc3_gadget_ep0_queue()`, `dwc3_gadget_ep0_set_halt()`, `dwc3_ep0_out_start()`, `dwc3_ep0_send_delayed_status()`, `dwc3_ep0_end_control_data()`, and `dwc3_ep0_interrupt()`. Core helpers include `dwc3_ep0_prepare_one_trb()`, `dwc3_ep0_start_trans()`, `dwc3_ep0_stall_and_restart()`, `dwc3_ep0_std_request()`, and phase completion handlers.

## Control flow
`dwc3_ep0_out_start()` primes endpoint 0 for an 8-byte SETUP packet. On transfer complete in setup phase, `dwc3_ep0_inspect_setup()` parses the request, decides two-stage versus three-stage control flow, handles standard requests locally when possible, or delegates to the gadget driver. Queued gadget requests start DATA transfers immediately for three-stage requests to avoid missing back-to-back SETUP cases. DATA completion calculates actual bytes, handles bounce/alignment or zero-packet TRBs, detects setup-pending status, gives requests back, or stalls on invalid IN shortfall. Xfer-not-ready status events start STATUS phase unless delayed status is active. STATUS completion gives back pending status requests, applies test mode if requested, notices setup-pending status, resets to setup phase, and primes EP0 again.

## Dependencies
Depends on DWC3 core/gadget headers, DWC3 endpoint commands, TRB definitions, USB chapter 9 constants, Linux USB gadget/composite APIs, DMA mapping, spinlocks, lists, trace/debug helpers, and runtime connection state maintained by the gadget core.

## Integration points
The file is the EP0 engine used by the DWC3 gadget driver. It calls gadget-driver `.setup()` callbacks for non-local requests, uses `dwc3_send_gadget_ep_cmd()` and `dwc3_send_gadget_generic_command()` to program hardware, uses `dwc3_gadget_giveback()` for completion, and updates USB gadget state for address/configuration transitions.

## Risks
EP0 shares TRB storage between physical endpoints 0 and 1, so pending-list and `trb_enqueue` handling must stay strict. The DATA phase deliberately starts early due to DWC3 programming-model limitations; changing that can break back-to-back SETUP compliance cases. OUT transfers with non-maxpacket-aligned lengths use bounce TRBs. Delayed status and ClearFeature(Halt) interactions rely on flags such as `DWC3_EP_END_TRANSFER_PENDING`. Request delegation temporarily drops the DWC3 spinlock when async callbacks are enabled.

## Test/build signals
Build requires gadget-mode DWC3 core support and USB chapter 9/gadget APIs. Runtime signals include enumeration through SET_ADDRESS and SET_CONFIGURATION, GET_STATUS correctness for device/interface/endpoint, U1/U2 enable behavior, SET_SEL and isoch delay handling, endpoint halt/clear halt, delayed-status gadget drivers, control transfer stalls on invalid requests, test-mode entry, and recovery after setup-pending or disconnect.
