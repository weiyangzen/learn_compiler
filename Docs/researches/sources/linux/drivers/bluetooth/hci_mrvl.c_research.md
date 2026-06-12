# Research: sources/linux/drivers/bluetooth/hci_mrvl.c

## Purpose
`hci_mrvl.c` implements the Marvell UART Bluetooth transport for 88W8897 and 88W8997-class devices. It supports a controller-driven firmware-download protocol, ACK/NAK handling for Marvell request packets, a helper-firmware bootstrap for some chips, and an alternate baud-rate update path when firmware may already be loaded by another driver such as Wi-Fi.

## Important APIs/data structures
- `struct mrvl_data` contains `rx_skb`, normal HCI TX queue `txq`, firmware/raw-data queue `rawq`, state flags, pending firmware fragment length `tx_len`, and chip version fields.
- `struct hci_mrvl_pkt` is the 4-byte request header used for chip-version and firmware-request exchanges.
- `mrvl_recv_fw_req()` validates Marvell headers, ACKs/NAKs them, and wakes the firmware sender with the requested fragment size.
- `mrvl_load_firmware()` waits for controller firmware requests and responds by queueing raw firmware fragments of the requested length.
- `mrvl_setup()` runs the helper-firmware bootstrap, changes baud rate, then downloads the main Bluetooth firmware.
- `mrvl_set_baudrate()` supports the 8997 path by waiting for CTS, issuing a baud-rate command, switching serdev speed, and forcing vendor detection afterward.

## Control flow
- Open path:
  - `mrvl_open()` requires flow control support, allocates state, initializes queues, marks chip-version pending, and opens the serdev device when applicable.
- RX path:
  - `mrvl_recv()` rejects traffic until either firmware loading is in progress or firmware is marked loaded, then uses `h4_recv_buf()` with standard HCI packets plus Marvell firmware-request/chip-version packet types.
  - `mrvl_recv_chip_ver()` and `mrvl_recv_fw_req()` validate mirrored headers, send ACK/NAK, update state, and wake waiters via flag bits.
- TX path:
  - `mrvl_enqueue()` queues standard HCI skbs.
  - `mrvl_dequeue()` sends normal HCI traffic first, then raw firmware fragments from `rawq`; HCI skbs get the H4 type prepended while raw firmware data keeps Marvell’s `MRVL_RAW_DATA` type.
- Firmware path:
  - `mrvl_setup()` enables flow control, downloads `mrvl/helper_uart_3000000.bin`, waits until queued bytes are fully sent, changes host speed, disables flow control, then downloads `mrvl/uart8897_bt.bin`.
  - `mrvl_load_firmware()` is controller-driven: the device requests fragment sizes, and the host only sends the next chunk after a request arrives.
- Alternate 8997 path:
  - `mrvl_set_baudrate()` assumes firmware may already be present, waits for CTS as readiness signal, sends baud-rate VSC, switches serdev speed, and requests post-change vendor detection.

## Dependencies
- Generic HCI UART/H4 reassembly infrastructure.
- Serdev and firmware-loading APIs.
- Bluetooth core synchronous command helpers and wait-on-bit primitives.

## Integration points
- Registers HCI UART protocol `HCI_UART_MRVL` using two protocol descriptors:
  - `mrvl_proto_8897` for helper+main firmware download.
  - `mrvl_proto_8997` for in-place baud-rate switching.
- Registers serdev driver `hci_uart_mrvl` with OF matches `mrvl,88w8897` and `mrvl,88w8997`.
- Uses `HCI_UART_VND_DETECT` to force a post-baud-rate local-version read in the common core.

## Risks
- Firmware loading is completely device-driven; if request packets stop or are malformed, the host stalls waiting on `STATE_FW_REQ_PENDING`.
- The receive path intentionally drops pre-firmware noise; if state flags are wrong, valid early traffic may be ignored.
- Header validation relies on mirrored `lhs/rhs` XOR semantics; subtle corruption leads to ACK/NAK loops.
- The helper/main firmware filenames are hardcoded for the 8897 setup path, which limits flexibility.
- 8997 readiness is inferred from CTS alone when firmware may come from another subsystem, which is a practical but indirect synchronization signal.

## Test/build signals
- Build signals:
  - OF-based serdev binding with two protocol variants.
  - No separate platform-device path in this file.
- Runtime signals:
  - Chip version ACK and firmware request/ACK traffic are the main bootstrap diagnostics.
  - “Firmware loading complete” and successful post-change vendor detection validate the two supported bring-up modes.
