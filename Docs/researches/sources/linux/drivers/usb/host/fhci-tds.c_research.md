# Research: sources/linux/drivers/usb/host/fhci-tds.c

## Purpose
`fhci-tds.c` is FHCI's hardware transaction descriptor and endpoint-zero buffer-descriptor layer. It allocates and initializes the QE USB endpoint-zero TD ring, translates `struct packet` submissions into hardware buffer descriptors, confirms completed descriptors back into FHCI packet/TD status, and flushes or restarts descriptor rings after errors or frame transitions.

## Important APIs/Data Structures
- `struct usb_td` models the QE USB transmit buffer descriptor with status, length, buffer pointer, and extra fields.
- TD bit definitions such as `TD_R`, `TD_W`, `TD_I`, `TD_L`, `TD_TC`, token bits, PID bits, low-speed bit, and error bits encode hardware descriptor state.
- `fhci_create_ep()` allocates an endpoint object, MURAM descriptor ring plus endpoint PRAM, packet queues, and dummy receive buffers.
- `fhci_init_ep_registers()` programs QE endpoint registers and endpoint PRAM.
- `fhci_host_transaction()` fills one hardware descriptor for an IN/OUT/SETUP packet and starts transmission when needed.
- `fhci_td_transaction_confirm()` drains completed hardware descriptors and calls `fhci_transaction_confirm()`.
- `fhci_flush_bds()`, `fhci_flush_actual_frame()`, `fhci_tx_conf_interrupt()`, and `fhci_host_transmit_actual_frame()` maintain descriptor-ring state across flushes, interrupts, and dummy BD boundaries.

## Control Flow
Endpoint creation allocates a ring of hardware TDs in CPM MURAM followed by endpoint PRAM, allocates FIFO-backed software queues for pending confirmation packets, empty packet objects, and dummy buffers, initializes all descriptors, and sets the wrap bit on the final descriptor. Endpoint register initialization binds endpoint zero to the MURAM PRAM offsets and bus-mode settings.

To transmit, `fhci_host_transaction()` temporarily disables FHCI interrupts, reserves the next free descriptor, writes the physical buffer pointer, token/address/endpoint metadata, PID/toggle/CRC/low-speed bits, and length, queues the packet for confirmation, and starts the QE FIFO if this is the first pending confirmation. Completion walks descriptors from `conf_td`, skips dummy markers, clears descriptor fields, maps hardware error bits to FHCI `USB_TD_*` status, adjusts IN lengths for CRC, and passes the packet to scheduler-level confirmation.

Flush paths mark ready descriptors as timeouts, clear dummy descriptors, drain confirmations, reset descriptor contents and PRAM pointers, and restore endpoint ring cursors. Dummy descriptors are used to stop or align frame transmission boundaries without confusing normal packet confirmation.

## Dependencies
This file depends on CPM MURAM allocation/address conversion, QE USB register commands, Linux kfifo helpers wrapped in `fhci.h`, DMA/physical address conversion through `virt_to_phys()`, FHCI interrupt enable/disable helpers, and scheduler callbacks from `fhci-sched.c`.

## Integration Points
- Called by `fhci_usb_init()` for endpoint-zero setup.
- Called by `add_packet()` in `fhci-sched.c` for every hardware packet submission.
- TX confirmation events in `fhci_irq()` call `fhci_tx_conf_interrupt()`.
- Port disable, abort, and frame-rotation paths call flush helpers to convert in-flight hardware state into software completions.

## Risks
- The descriptor ring uses hardware-owned ready bits and software cursors; incorrect cursor advancement can desynchronize `empty_td`, `conf_td`, and QE PRAM pointers.
- `virt_to_phys(pkt->data)` assumes packet buffers are suitable for the QE USB engine; cache coherency and memory placement are platform-sensitive.
- Dummy BD markers use magic buffer-pointer values; accidental collision or incorrect cleanup could drop confirmations.
- Error decoding has separate TX/RX interpretations for overlapping status bits, so changes must preserve the `TD_RXER` distinction.

## Test/Build Signals
This file builds into `fhci-y`. Runtime signals include successful endpoint-zero creation, stable descriptor-ring operation under sustained control/bulk traffic, correct TX confirmation/error interrupts, no descriptor leaks after port disable/reset, and correct recovery from frame flushes or aborted transmissions.
