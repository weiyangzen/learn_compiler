# Research: sources/linux/drivers/usb/gadget/udc/at91_udc.c

## Purpose

This file implements the AT91-series full-speed USB Device Port gadget controller driver. The controller is PIO-only, so the driver moves data through endpoint FIFOs rather than DMA. It manages endpoint enablement, request queues, EP0 setup and status handling, bus reset/suspend/resume interrupts, VBUS detection through GPIO or polling, pullup control for several SoC variants, and platform driver registration.

## Important APIs and Data Structures

- `ep_info[]` defines the six exposed endpoints and their gadget capability flags.
- `at91_ep_ops` implements endpoint enable, disable, allocate/free request, queue, dequeue, and halt.
- `at91_udc_ops` implements gadget frame number, wakeup, VBUS session, pullup, self-powered flag, UDC start, and UDC stop behavior.
- `read_fifo()` and `write_fifo()` are the central PIO transfer routines.
- `handle_setup()` and `handle_ep0()` implement control endpoint protocol.
- `handle_ep()` processes non-control endpoint interrupt status.
- `at91_udc_irq()` is the main UDP interrupt handler.
- SoC capability structures such as `at91rm9200_udc_caps`, `at91sam9260_udc_caps`, `at91sam9261_udc_caps`, and `at91sam9263_udc_caps` provide endpoint sizing and pullup implementations.

The file operates on `struct at91_udc`, `struct at91_ep`, and `struct at91_request` from `at91_udc.h`.

## Control Flow

Probe allocates the controller object, parses device tree GPIOs and compatible data, initializes endpoint names and capabilities, maps the UDP register block, calls the SoC-specific capability initializer, prepares clocks, disables the transceiver and interrupts, requests the UDP IRQ, configures optional VBUS IRQ or polling, registers the gadget UDC, and creates optional proc debug output.

Endpoint enable validates descriptor type, endpoint identity, max packet size, direction, and transfer type. It programs endpoint type and direction into the CSR, sets `AT91_UDP_EPEDS`, updates max packet state, and resets the endpoint FIFO. Queueing initializes request state and, when the endpoint queue is empty and not stopped, tries to start PIO immediately. IN endpoints call `write_fifo()`; OUT endpoints call `read_fifo()`. EP0 queueing also handles pending setup state and deferred configuration acknowledgement.

`read_fifo()` reads OUT packets from bank 0 or bank 1, handles ping-pong bank switching, detects overflow against request length, and completes on short packet or full request. `write_fifo()` writes one IN packet, handles zero-length packet semantics through `req->zero`, marks `TXPKTRDY`, and completes the request when the final packet is queued.

EP0 setup handling reads an 8-byte setup packet from FIFO, sets control direction, locally handles standard requests that touch hardware (`SET_ADDRESS`, `SET_CONFIGURATION`, `GET_STATUS`, remote wakeup feature, endpoint halt feature), and delegates other requests to the gadget driver's setup callback. Address and configuration changes are delayed until the status stage is acknowledged as required by USB control transfer rules.

The main IRQ handler temporarily turns clocks on if needed, rescans pending status up to five times, handles bus reset by resetting gadget state and enabling EP0, handles suspend and resume by toggling interrupt enables and forwarding gadget callbacks, and dispatches endpoint interrupts to `handle_ep0()` or `handle_ep()`.

## Dependencies

The file uses Linux USB gadget APIs, GPIO descriptors, clocks, interrupts, timers/workqueues for VBUS polling, procfs debug output when enabled, device tree matching, syscon/regmap for selected pullup controls, and register definitions from `at91_udc.h`. It also calls `at91_suspend_entering_slow_clock()` for suspend policy.

## Integration Points

The platform driver binds AT91-compatible device tree nodes and exposes `driver_name = "at91_udc"` to the gadget framework. Gadget functions consume the endpoints through the standard gadget API. VBUS state controls whether the software pullup is active and whether clocks are enabled. The SoC-specific `caps` table integrates board differences in endpoint max packet sizes and D+ pullup control. Optional proc output at `driver/udc` provides runtime diagnostics.

## Risks

CSR writes are side-effect sensitive; the file carefully uses `SET_FX` and `CLR_FX` masks because writing back a raw CSR can accidentally change hardware state. PIO IN completion increments `req->actual` before the host ACK, so byte counts can be imprecise after faults. The driver does not support deferred control-OUT responses and explicitly stalls that case. Ping-pong FIFO handling includes a dummy read to work around stale RX count after bank updates.

Power and clock control are tied to VBUS and suspend state, so missing or inaccurate VBUS GPIO wiring can affect enumeration and wake behavior. SoC-specific pullup paths use different mechanisms: GPIO, TXVC register, or matrix syscon. Endpoint halt sequencing returns `-EAGAIN` for busy IN endpoints.

## Test and Build Signals

Build signals include successful compilation with `at91_udc.h`, GPIO descriptor APIs, syscon/regmap support, and platform PM hooks. Runtime signals include full-speed enumeration, successful standard control requests, correct delayed address assignment, bulk/interrupt/iso PIO transfers within endpoint packet limits, VBUS connect/disconnect detection, suspend/resume callbacks, remote wakeup behavior when enabled, and stable proc debug output when configured.
