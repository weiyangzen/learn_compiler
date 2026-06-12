# Research: sources/linux/drivers/bluetooth/bluecard_cs.c

## Purpose
`bluecard_cs.c` is the PCMCIA HCI driver for Anycom BlueCard devices. It manages low-level FPGA/register interaction, packet buffering, LED behavior, interrupt-driven RX/TX, optional baud-rate negotiation, and HCI registration over the PCCARD bus.

## Important APIs/data structures
- `struct bluecard_info`: per-card state with the `pcmcia_device`, `hci_dev`, spinlock, LED timer, TX queue/state bits, RX parser state, control register shadow, and hardware feature bits.
- Hardware/control constants:
  - register offsets such as `REG_COMMAND`, `REG_INTERRUPT`, `REG_CONTROL`, `REG_RX_CONTROL`
  - TX state bits like `XMIT_BUF_ONE_READY`, `XMIT_BUF_TWO_READY`, `XMIT_SENDING_READY`
  - RX parser states like `RECV_WAIT_PACKET_TYPE` and `RECV_WAIT_DATA`
  - special pseudo packet types for baud rate changes.
- Core routines:
  - low-level I/O: `bluecard_write()`, `bluecard_read()`
  - transport/IRQ: `bluecard_write_wakeup()`, `bluecard_receive()`, `bluecard_interrupt()`
  - HCI hooks: `bluecard_hci_open()`, `bluecard_hci_close()`, `bluecard_hci_send_frame()`, `bluecard_hci_flush()`, `bluecard_hci_set_baud_rate()`
  - lifecycle: `bluecard_open()`, `bluecard_close()`, `bluecard_config()`, `bluecard_release()`, `bluecard_probe()`

## Control flow
- PCMCIA probe allocates `bluecard_info`, enables IRQ configuration flags, and delegates hardware setup to `bluecard_config()`.
- `bluecard_config()` searches for a workable I/O port window, requests an IRQ, enables the PCMCIA device, and opens the card with `bluecard_open()`.
- `bluecard_open()` allocates/registers an `hci_dev`, reads card capability bits, resets the card/FPGA, powers the Bluetooth logic, enables interrupts, primes RX buffers, marks the card ready, configures RTS thresholds, waits for hardware stabilization, and finally registers the HCI device.
- TX path queues HCI skbs in `bluecard_hci_send_frame()`, then `bluecard_write_wakeup()` chooses one of two card-side TX buffers, writes up to 15 bytes at a time to the windowed register space, triggers FPGA transmission, and handles special baud-rate packets by temporarily disabling RTS and reprogramming the control register.
- RX path is interrupt-driven: `bluecard_interrupt()` disables interrupts, reads the interrupt status register, drains receive windows via `bluecard_receive()`, marks TX buffers ready as hardware frees them, acknowledges interrupt bits, and reenables interrupts.
- `bluecard_receive()` reconstructs HCI event/ACL/SCO packets byte-by-byte from the device’s register windows. A packet type `0x00` on certain offsets acts as an initialization handshake that marks TX buffers ready and enables transmission.
- Close/release stops LEDs, resets hardware, unregisters/frees the HCI device, and disables the PCMCIA function.

## Dependencies
- PCMCIA/Card Services APIs for configuration, IRQ request, and device enable/disable.
- I/O port accessors (`inb`, `outb`, `outb_p`) and timer APIs.
- BlueZ HCI core for packet allocation, parsing, and device registration.
- skb queues plus spinlocks for interrupt-safe transport state.

## Integration points
- Registers an `HCI_PCCARD` device with the Bluetooth stack.
- Depends on card-specific register protocol and dual-buffer transmit/rx windows.
- Uses PCMCIA product-ID matching for specific Anycom/BlueCard variants.

## Risks
- The driver is tightly coupled to undocumented hardware register behavior, magic timing delays, and special initialization packet semantics.
- TX/RX state is maintained across interrupt context and HCI send context; mistakes in ready-bit handling can deadlock transmission.
- Baud-rate switching uses multi-step timed sequences with `mdelay()`, which is fragile and blocks execution.
- RX parsing is byte-stream based with fixed header-state transitions; malformed hardware data can desynchronize the parser.

## Test/build signals
- Build signals:
  - enabled by `CONFIG_BT_HCIBLUECARD`,
  - depends on `PCMCIA && HAS_IOPORT`.
- Runtime signals:
  - HCI stats are updated for TX/RX/error paths,
  - LED behavior reflects activity and card capabilities,
  - successful initialization requires card-ready handshake and HCI registration.
