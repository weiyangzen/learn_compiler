# Research: sources/linux/drivers/bluetooth/btsdio.c

## Purpose
`btsdio.c` implements a generic Bluetooth-over-SDIO transport driver for Type-A and Type-B SDIO Bluetooth functions. It wraps SDIO register/block transfers in the Linux HCI device model, handling packet framing, interrupt-driven receive, queued transmit, and SDIO probe/remove lifecycle.

## Important APIs/data structures
- `struct btsdio_data`: per-device state holding the `hci_dev`, `sdio_func`, a work item for deferred TX, and the transmit queue.
- Register definitions such as `REG_RDAT`, `REG_TDAT`, `REG_PC_RRT`, `REG_EN_INTRD`, and `REG_MD_SET`: these define the transport-specific SDIO register interface.
- `btsdio_tx_packet()`: prepends the 4-byte Type-A SDIO header and writes an SDIO block to the transmit register.
- `btsdio_rx_packet()`: reads the 4-byte header, validates length, fetches payload data, maps the packet type into HCI, and forwards it with `hci_recv_frame()`.
- `btsdio_open()` / `btsdio_close()`: enable or disable the SDIO function and IRQ handling.
- `btsdio_send_frame()`: HCI send callback that classifies packet types, updates stats, enqueues the skb, and schedules TX work.
- `btsdio_probe()` / `btsdio_remove()`: allocate state, ignore specific soldered Broadcom cases, create/register the HCI device, and tear it down at removal.

## Control flow
1. `btsdio_probe()` matches an SDIO Bluetooth function, rejects some non-removable Broadcom devices that use UART instead of SDIO for Bluetooth, allocates `btsdio_data`, and registers an `hci_dev`.
2. When BlueZ opens the controller, `btsdio_open()` enables the SDIO function, claims the IRQ, sets Type-B mode if needed, and enables interrupt delivery.
3. Outbound HCI packets reach `btsdio_send_frame()`, which updates per-type counters, enqueues the skb, and schedules `btsdio_work()`.
4. `btsdio_work()` claims the host and drains the transmit queue through `btsdio_tx_packet()`. On failure it requeues the current skb and bumps `err_tx`.
5. Incoming interrupts invoke `btsdio_interrupt()`. If data-ready is set, it clears the interrupt, calls `btsdio_rx_packet()`, and requests a read retry on errors.
6. `btsdio_close()` disables interrupts, releases the SDIO IRQ, and disables the SDIO function. `btsdio_remove()` cancels work and unregisters the HCI device.

## Dependencies
- MMC/SDIO core APIs: `sdio_enable_func`, `sdio_claim_irq`, `sdio_readsb`, `sdio_writesb`, `sdio_claim_host`, and register read/write helpers.
- Bluetooth HCI core for device allocation/registration and frame delivery.
- `mmc_card_is_removable()` and Broadcom SDIO IDs to detect boards where this SDIO function should be ignored.

## Integration points
- Registers as `module_sdio_driver(btsdio_driver)` and exposes a generic HCI controller on bus type `HCI_SDIO`.
- Upper Bluetooth layers interact solely through the standard HCI callbacks (`open`, `close`, `flush`, `send`).
- The Broadcom ignore path explicitly avoids conflicting with UART-based Bluetooth setups on combo chips.

## Risks
- Packet framing is rigid: header length underflow/overflow or unknown packet types return protocol errors and can stall communication.
- TX retry behavior depends on the worker requeueing only the failed skb; repeated host errors can leave the queue permanently backlogged.
- Receive OOM returns `-ENOMEM` and relies on later retries to recover.
- The driver is generic and does not include vendor firmware loading or deep power-management logic, so board-specific requirements must be handled elsewhere.

## Test/build signals
- Build signal: driver is self-contained and ends with `module_sdio_driver(btsdio_driver)`.
- Runtime success signals: `hci_register_dev()` succeeds, interrupts drive `byte_rx`/`byte_tx` counters, and HCI packet types are accepted in `btsdio_rx_packet()`.
- Runtime failure signals: invalid packet lengths produce `-EILSEQ`, unknown packet types return `-EINVAL`, and probe rejects the ignored Broadcom combinations with `-ENODEV`.
