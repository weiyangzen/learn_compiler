# Research: sources/linux/drivers/usb/gadget/udc/goku_udc.c

## Purpose

This file implements the Toshiba TC86C001 "Goku-S" USB device controller as a PCI-backed Linux USB gadget UDC. The controller offers EP0 plus three semi-configurable bulk/interrupt endpoints, supports full-speed operation, uses PIO for general transfers, and can optionally use DMA for endpoint 2 IN and endpoint 1 OUT. The driver handles PCI resource binding, endpoint configuration, request queueing/completion, EP0 setup delegation, power-detect connect/disconnect, suspend/resume, and shared IRQ processing.

## Important APIs and Data Structures

- `goku_ep_ops` implements endpoint operations: enable/disable, request allocation/free, queue/dequeue, halt, FIFO status, and FIFO flush.
- `goku_ops` implements gadget operations: `get_frame`, `udc_start`, `udc_stop`, and `match_ep`.
- `goku_pci_driver` binds to Toshiba PCI device `0x102f:0x0107` with class `PCI_CLASS_SERIAL_USB_DEVICE`.
- `struct goku_udc_regs`, `struct goku_ep`, `struct goku_request`, `enum ep0state`, and `struct goku_udc` are defined in `goku_udc.h`.
- `command()` writes endpoint commands such as reset, stall, clear stall, FIFO disable/enable, and FIFO clear to the hardware command register.
- `write_fifo()` and `read_fifo()` implement PIO transfers, while `start_dma()`, `dma_advance()`, and `abort_dma()` manage DMA paths.
- `done()` removes a request from its endpoint queue, unmaps DMA when needed, and calls `usb_gadget_giveback_request()`.

## Control Flow

`goku_probe()` allocates controller state, enables the PCI device, claims BAR0, maps registers, resets/reinitializes the hardware and software endpoints, requests the shared IRQ, enables PCI bus mastering if DMA is configured, optionally creates a proc debug node, and registers the gadget UDC with a release callback.

Endpoint enablement validates descriptor type, endpoint number, supported transfer type, max packet size, and hardware invalid state. It chooses direction from the descriptor, decides whether DMA is usable for the fixed endpoint number, programs double-buffering and PIO/DMA mode for endpoints 1 and 2, writes endpoint mode, sends a reset command, and marks the endpoint active.

Request queueing in `goku_queue()` validates request and endpoint state, maps DMA if the endpoint is in DMA mode, initializes request status/actual, forces EP0 IN zero-length behavior, and starts the request immediately if the queue is empty and the endpoint is not stopped. PIO starts with `write_fifo()` or `read_fifo()`, while DMA starts with `start_dma()`. If work remains queued for a non-DMA non-EP0 endpoint, the corresponding dataset interrupt is enabled.

PIO IN writes at most one packet to the FIFO, marks EOP on a short/last packet, and completes the request once all data is staged. PIO OUT reads active packet buffers, detects short packets or expected length completion, handles overflow by discarding extra packet data, and completes requests. For double-buffered OUT endpoints it loops to drain a second buffer quickly.

EP0 starts in `ep0_start()`, which resets hardware, reinitializes endpoint state, configures hardware-handled standard request modes, clears descriptor memory, pulls up D+, enables device-wide and EP0 interrupts, sets full-speed, and enters `EP0_IDLE`. `ep0_setup()` reads setup fields from registers, nukes old EP0 activity, selects IN or OUT data state, internally handles CLEAR_FEATURE for endpoint halt/device remote wakeup cases that need synchronization, records SET_CONFIGURATION state for later hardware update, and delegates remaining setup packets to the gadget driver.

`goku_irq()` loops through pending enabled interrupts with a rescan limit. Device-wide handling covers system error, power detect connect/disconnect, suspend/resume callbacks, and USB reset completion. EP0 handling covers setup, status NAK early-status behavior, and EP0 FIFO progress. DMA completions advance fixed DMA endpoints. PIO dataset interrupts advance endpoints 1 through 3 and disable their IRQ when queues empty.

Remove unregisters the gadget UDC, removes debug proc state, resets hardware, releases IRQ, unmaps BAR0, releases the memory region, disables PCI, and leaves final freeing to `gadget_release()`.

## Dependencies

- Linux PCI, IRQ, MMIO, procfs/seq_file, USB gadget, and request mapping APIs.
- Goku register definitions and private structures from `goku_udc.h`.
- The gadget core for UDC registration and gadget-driver bind/unbind callbacks.
- PCI BAR0 must expose the full Goku register map, and the PCI IRQ must be configured.
- Optional debug output depends on `CONFIG_USB_GADGET_DEBUG_FILES`, `DEBUG`, `VERBOSE`, and `USB_TRACE` compile-time settings.

## Integration Points

- Gadget functions bind through `goku_udc_start()`, which stores `dev->driver` and enables host detection/EP0. Unbind calls `goku_udc_stop()`, clears the driver, and stops activity.
- `goku_match_ep()` biases autoconfiguration: interrupt descriptors prefer endpoint 3, bulk IN prefers endpoint 2 because DMA may be available, and other cases fall back to generic matching elsewhere.
- Power detect interrupt is the physical connect/disconnect integration point. On connect it starts EP0 and pullup; on disconnect it stops activity and returns to device-wide interrupt monitoring.
- The proc node `driver/udc`, when enabled, exposes interrupt masks, DMA state, endpoint status, and queued requests.

## Risks

- OUT DMA is intentionally disabled by default because the hardware hides short-packet transfer boundaries and has unreliable abort behavior; enabling `use_dma == 2` risks protocol breakage.
- IN DMA abort paths are documented as not behaving exactly as expected. Dequeue and disable paths that abort active DMA need careful testing.
- FIFO clear also clears endpoint halt state, so `goku_fifo_flush()` can have side effects beyond emptying data.
- The driver uses fixed endpoint numbering and limited transfer types, so gadget functions that expect flexible endpoint selection may fail autoconfiguration.
- The IRQ handler intentionally rescans up to five times; pathological interrupt storms or missed acknowledgements could still leave status pending.
- `use_dma` module parameter code is compiled out with `#if 0`, so runtime DMA policy is effectively fixed by the source value.

## Test and Build Signals

- Build signals include successful compilation with PCI and USB gadget support, plus optional proc debug support.
- Probe should log controller description, version, IRQ, and PCI memory mapping without BAR or IRQ errors.
- Enumeration tests should cover power detect connect, EP0 setup delegation, SET_CONFIGURATION, CLEAR_FEATURE endpoint halt, disconnect, suspend, and resume.
- Data tests should cover PIO IN/OUT on endpoints 1-3, DMA IN on endpoint 2 when enabled, endpoint dequeue while active, halt/clear halt restart, FIFO status/flush, overflow handling on OUT, and zero-length EP0 IN status behavior.
