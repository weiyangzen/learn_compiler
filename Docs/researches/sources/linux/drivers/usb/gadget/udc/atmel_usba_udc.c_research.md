# Research: sources/linux/drivers/usb/gadget/udc/atmel_usba_udc.c

## Purpose

This file implements the Atmel USBA high-speed USB device controller driver. It configures endpoint FIFOs, supports FIFO and DMA request paths, handles EP0 as a control-transfer state machine, processes endpoint and DMA interrupts, manages VBUS and clock state, applies SoC errata hooks, registers the gadget UDC, and exposes optional debugfs diagnostics.

## Important APIs and Data Structures

- `usba_ep_ops` implements endpoint enable, disable, allocate/free request, queue, dequeue, halt, FIFO status, and FIFO flush.
- `usba_udc_ops` implements gadget frame number, remote wakeup, self-powered state, pullup, UDC start/stop, and endpoint matching.
- `mode_1_cfg` through `mode_4_cfg` and `fifo_mode` select optional static FIFO layouts; mode zero uses autoconfiguration.
- `submit_request()`, `submit_next_request()`, `next_fifo_transaction()`, `receive_data()`, `queue_dma()`, and `usba_dma_irq()` implement data movement.
- `handle_ep0_setup()` handles selected standard requests locally and delegates the rest.
- `usba_control_irq()` drives EP0 state transitions.
- `usba_ep_irq()` handles non-control FIFO endpoints.
- `usba_udc_irq()` is the top-level interrupt handler for suspend, wake, resume, reset, endpoint, and DMA events.
- Device tree configuration tables map compatible strings to endpoint capabilities and errata callbacks.

The file uses structures and register helpers from `atmel_usba_udc.h`, especially `struct usba_udc`, `struct usba_ep`, `struct usba_request`, `struct usba_fifo_cfg`, `struct usba_ep_config`, and `enum usba_ctrl_state`.

## Control Flow

Probe maps the controller and FIFO MMIO resources, obtains IRQ and clocks, initializes locks and platform state, disables the controller from a clean slate, parses device tree endpoint and errata configuration through `atmel_udc_of_init()`, requests the main IRQ, optionally requests a threaded VBUS IRQ, registers the gadget UDC, and initializes debugfs entries.

Endpoint matching can tune FIFO size and bank count before a gadget claims an endpoint. Endpoint enable validates descriptor address, endpoint index, max packet size, transfer type, direction, and ISO capability. It writes endpoint configuration, enables the endpoint, and enables endpoint and DMA interrupts as appropriate. Queueing chooses DMA when the endpoint supports it; otherwise it arms TX or RX endpoint interrupts and relies on FIFO copies.

FIFO IN transfers are broken into max-packet transactions by `next_fifo_transaction()`, which writes data to endpoint FIFO and marks `USBA_TX_PK_RDY`. FIFO OUT transfers use `receive_data()`, which reads byte counts from status, copies from FIFO, clears ready state, completes requests on short or full packets, and sends control status when needed. DMA queueing maps the request, programs DMA buffer length and interrupt bits, submits immediately if the queue was empty, and completes in `usba_dma_irq()`.

EP0 is controlled by `usba_control_irq()`. It responds to TX-ready, TX-complete, RX-ready, and RX-setup events according to `ep->state`. `handle_ep0_setup()` locally handles `GET_STATUS`, remote wakeup and endpoint halt features, `SET_ADDRESS`, and USB test mode sequencing. Other requests are delegated to the gadget driver's setup callback. Address enablement and test mode entry occur after the status stage.

The top-level ISR manages bus state first: suspend disables bias and stops clocks, wake restarts clocks, resume restores suspend IRQs and calls gadget resume, reset clears endpoints, reports gadget reset, determines full/high speed, configures EP0, and reprograms preallocated endpoints. It then dispatches DMA and endpoint interrupt bits to per-endpoint handlers.

## Dependencies

The file depends on Linux USB gadget APIs, DMA mapping, debugfs, clocks, GPIO descriptors, IRQ APIs, platform resources, device tree matching, syscon/regmap for PMC errata, PM wake APIs, and register definitions from `atmel_usba_udc.h`.

## Integration Points

The platform driver binds `atmel,at91sam9rl-udc`, `atmel,at91sam9g45-udc`, `atmel,sama5d3-udc`, and `microchip,sam9x60-udc`. Gadget functions use the exposed endpoint list and gadget ops. VBUS GPIO state gates controller start/stop when present; otherwise the driver assumes always-on. Errata callbacks integrate with PMC registers for bias toggling or bias pulses. Debugfs exposes queue, DMA status, state, and register snapshots when configured.

## Risks

The control endpoint state machine has many legal and illegal transitions; unexpected RX or TX events result in protocol stall. DMA request lengths are limited to 65536 bytes by the 16-bit DMA length field. DMA dequeue must stop the channel, reset the FIFO, and update actual bytes from residual length, so timeout or stale status can misreport completion. Suspend handling stops clocks from interrupt context after bias changes, so wake/resume paths must restore clocks before touching registers.

FIFO layout is configurable and can be autoconfigured late in endpoint matching; incorrect bank or FIFO size setup can make endpoint mapping fail. Test mode handling resets all endpoints and repurposes EP0 for special traffic. The file contains explicit warnings for odd EP0 mapping failures and for DMA status inconsistencies.

## Test and Build Signals

Build signals include successful compilation with debugfs enabled and disabled, valid OF match data, and no missing register helpers from the header. Runtime signals include high-speed and full-speed enumeration, successful EP0 standard requests and delegated setup requests, DMA transfers on capable endpoints, FIFO transfers on non-DMA endpoints, correct ZLP and short packet handling, VBUS connect/disconnect behavior, suspend/wake/resume callback delivery, test mode entry, and usable debugfs queue/register snapshots.
