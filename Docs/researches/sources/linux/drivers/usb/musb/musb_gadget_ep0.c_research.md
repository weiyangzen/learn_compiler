# Research: sources/linux/drivers/usb/musb/musb_gadget_ep0.c

## Purpose
`musb_gadget_ep0.c` implements peripheral-mode endpoint zero, the USB control endpoint. It handles mandatory standard control requests, manages the EP0 control transfer state machine, delegates class/vendor and most configuration requests to the active gadget driver, and exposes EP0-specific `usb_ep_ops`.

## Important APIs/data structures
- Exports `musb_g_ep0_irq()` and `musb_g_ep0_ops`.
- Uses `musb->ep0_state` with stages such as setup, TX data, RX data, ACK wait, status IN, status OUT, and idle.
- Uses `musb->ackpend`, `set_address`, `address`, `test_mode`, `test_mode_nr`, `may_wakeup`, and gadget OTG capability flags to defer status-stage actions correctly.
- `next_ep0_request(musb)` maps EP0 to `musb->endpoints[0].ep_in`, matching the code comment that EP0 always uses the IN-side endpoint object.
- Reuses `musb_g_giveback()`, `musb_alloc_request()`, and `musb_free_request()` from normal gadget code.

## Control flow
On EP0 interrupt, `musb_g_ep0_irq()` selects endpoint zero, reads CSR0 and COUNT0, and handles hardware status bits first: `DATAEND`, `SENTSTALL`, and `SETUPEND`. It then dispatches based on `musb->ep0_state`.

During setup processing, `musb_read_setup()` reads the 8-byte control request from FIFO, completes any stale EP0 request, initializes `ackpend`, clears pending set-address state, and chooses a data direction stage from `wLength` and `USB_DIR_IN`.

For standard requests handled by the controller, `service_in_request()` covers `GET_STATUS` through `service_tx_status_request()`, while `service_zero_data_request()` covers no-data standard requests such as `SET_ADDRESS`, remote wakeup feature changes, endpoint halt clear/set, USB test mode, and OTG HNP feature bits. Unhandled or class/vendor requests go through `forward_to_driver()`, which drops the MUSB lock around the gadget driver's `setup()` callback.

For control-IN data, `ep0_txstate()` writes up to `MUSB_EP0_FIFOSIZE` bytes into the FIFO, advances `request->actual`, chooses whether the next interrupt is another data packet or status OUT, and may complete the request immediately after loading the last packet. For control-OUT data, `ep0_rxstate()` reads FIFO bytes into the queued request buffer, detects overflow, advances to status IN at the end, and gives the request back before writing pending CSR bits when callbacks have not consumed `ackpend`.

`musb_g_ep0_queue()` accepts exactly one queued EP0 request in valid control stages and starts the relevant data or status phase. `musb_g_ep0_halt()` sends a control stall only in states where a stall is meaningful; enable, disable, and dequeue are rejected because EP0 is always present and not generally dequeuable.

## Dependencies
This file depends on `musb_core.h`, `musb_regs.h` constants through core includes, Linux USB control request definitions, and the gadget callback interface. It also depends on the locking and request-queue helpers from `musb_gadget.h`/`musb_gadget.c`.

## Integration points
The generic MUSB interrupt path calls `musb_g_ep0_irq()` for peripheral EP0 events. Gadget drivers submit EP0 responses through `musb_g_ep0_ops.queue` after their `setup()` callback. Normal endpoint halt clear/set may be triggered here by standard endpoint feature requests, so EP0 integrates directly with non-control `musb_ep` objects and `musb_ep_restart()`.

## Risks
- EP0 status timing is delicate: address changes and USB test-mode entry must occur only after the status phase.
- Lock drop around `gadget_driver->setup()` means endpoint selection and `ackpend` must be restored carefully.
- Delegated requests can return errors that must translate into STALL without leaving stale FIFO state.
- Endpoint halt handling in standard requests touches non-EP0 TXCSR/RXCSR and must restore endpoint zero selection.
- Deferred ACKs for OUT data are race-prone if the gadget driver queues buffers too late.

## Test/build signals
Compile coverage requires gadget or dual-role support and EP0 ops declared in `musb_gadget.h`. Runtime signals include enumeration, standard USB Chapter 9 tests, `SET_ADDRESS`, `GET_STATUS`, endpoint halt set/clear, USB test mode, malformed setup length handling, control-IN and control-OUT short packet behavior, and gadget-driver setup callback error paths.
