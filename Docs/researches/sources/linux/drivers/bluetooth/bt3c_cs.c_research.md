# Research: sources/linux/drivers/bluetooth/bt3c_cs.c

## Purpose
`bt3c_cs.c` is the PCMCIA HCI driver for 3Com BT3C cards. It combines firmware loading from an S-record-like image, register-level card I/O, interrupt-driven packet transport, and HCI registration on the PCCARD bus.

## Important APIs/data structures
- `struct bt3c_info`: per-card state with the `pcmcia_device`, `hci_dev`, spinlock, TX queue/state, and RX parser state.
- Register/I/O helpers:
  - `bt3c_address()`, `bt3c_put()`, `bt3c_get()`, `bt3c_read()`, `bt3c_io_write()`
- Transport routines:
  - `bt3c_write()`, `bt3c_write_wakeup()`, `bt3c_receive()`, `bt3c_interrupt()`
  - HCI hooks `bt3c_hci_open()`, `bt3c_hci_close()`, `bt3c_hci_flush()`, `bt3c_hci_send_frame()`
- Firmware bootstrap:
  - `bt3c_load_firmware()`
- Lifecycle/config:
  - `bt3c_open()`, `bt3c_close()`, `bt3c_config()`, `bt3c_release()`, `bt3c_probe()`

## Control flow
- PCMCIA probe allocates `bt3c_info`, sets auto-configuration flags, and enters `bt3c_config()`.
- `bt3c_config()` searches for a usable I/O range, first through normal config tuples and then through a relaxed serial-port style fallback, requests IRQs, enables the device, and opens it.
- `bt3c_open()` allocates/registers an `hci_dev`, requests firmware `BT3CPCC.bin`, downloads it with `bt3c_load_firmware()`, waits for hardware stabilization, and registers the HCI device.
- `bt3c_load_firmware()` resets the card, parses the firmware text as S-record-like entries, validates record checksums, writes data records into card memory/register space, and then boots the controller.
- TX path queues skbs and kicks `bt3c_write_wakeup()`, which writes the full frame to the FIFO-like hardware window and relies on interrupt-driven readiness to send subsequent frames.
- RX path is interrupt-driven: `bt3c_interrupt()` reads device status, reports antenna changes, dispatches `bt3c_receive()` for incoming bytes, clears the TX sending bit when transmit completion is reported, and acknowledges status registers.
- `bt3c_receive()` reconstructs HCI event/ACL/SCO packets byte-by-byte from device memory and forwards complete packets via `hci_recv_frame()`.
- Close/release unregisters/frees the HCI device and disables the PCMCIA function.

## Dependencies
- PCMCIA/Card Services configuration and IRQ APIs.
- Firmware loader for `BT3CPCC.bin`.
- Raw I/O port access and delay utilities.
- BlueZ HCI core for packet/device plumbing.

## Integration points
- Registers an `HCI_PCCARD` device after loading firmware.
- Uses a firmware format embedded in ASCII hex records rather than opaque binary chunks, making parser correctness part of transport bring-up.
- Matched to 3Com-specific PCMCIA product IDs.

## Risks
- Firmware parsing is strict and low-level; malformed records, checksum mismatches, or unexpected record types fail bring-up.
- The TX wakeup path only transmits one dequeued skb per wake cycle and depends on interrupt-driven clearing of `XMIT_SENDING`, so missed interrupts can stall transmission.
- RX parsing is byte-stream stateful and can desynchronize on corrupted data.
- Hardware sequencing relies on short `udelay()`/`msleep()` windows and magic addresses, making the driver sensitive to timing and undocumented chip behavior.

## Test/build signals
- Build signals:
  - enabled by `CONFIG_BT_HCIBT3C`,
  - `MODULE_FIRMWARE("BT3CPCC.bin")` advertises the required firmware.
- Runtime signals:
  - logs on bad firmware addresses, checksum failures, or load failures,
  - HCI stats updated during TX/RX,
  - successful bring-up requires firmware load and later HCI device registration.
