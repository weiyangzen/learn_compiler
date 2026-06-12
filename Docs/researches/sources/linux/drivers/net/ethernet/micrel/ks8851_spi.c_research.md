# Research: sources/linux/drivers/net/ethernet/micrel/ks8851_spi.c

## Purpose

`ks8851_spi.c` implements the SPI transport for the KS8851 common Ethernet driver. It supplies SPI-specific locking, register read/write transactions, RX/TX FIFO transactions, queued TX work handling, SPI probe/remove, OF and SPI module binding, PM hook wiring, and message verbosity parameter support.

The file delegates common network behavior to `ks8851_common.c`. Its main responsibility is to translate the common driver's register/FIFO callback contract into KS8851 SPI opcodes and `spi_sync()` messages, while batching transmitted packets through a workqueue so SPI transfers can sleep outside the netdevice transmit call path.

## Important APIs and Data Structures

- `struct ks8851_net_spi` embeds `struct ks8851_net` and adds a mutex, TX work item, bound `spi_device`, and reusable SPI message/transfer objects.
- `to_ks8851_spi()` converts common state to the SPI private container.
- SPI opcodes are `KS_SPIOP_RD`, `KS_SPIOP_WR`, `KS_SPIOP_RXFIFO`, and `KS_SPIOP_TXFIFO`.
- `MK_OP()` and `BYTE_EN()` construct KS8851 SPI register operation words with byte-enable information.
- `ks8851_lock_spi()` and `ks8851_unlock_spi()` use a mutex because SPI transfers may sleep.
- `ks8851_wrreg16_spi()`, `ks8851_rdreg()`, and `ks8851_rdreg16_spi()` implement register access.
- `ks8851_rdfifo_spi()` and `ks8851_wrfifo_spi()` implement RX and TX FIFO SPI transactions.
- `calc_txlen()` computes TX FIFO occupancy as `ALIGN(len + 4, 4)`.
- `ks8851_tx_work()` drains the common TX skb queue and performs sleeping SPI FIFO writes.
- `ks8851_start_xmit_spi()` is the transport-specific netdev TX callback installed into `struct ks8851_net`.
- `ks8851_probe_spi()` and `ks8851_remove_spi()` are SPI driver entry points.

## Control Flow

Probe begins in `ks8851_probe_spi()`. It allocates a managed Ethernet device sized for `struct ks8851_net_spi`, sets `spi->bits_per_word` to 8, initializes common callbacks with SPI operations, sets `flush_tx_work`, defines an interrupt mask including link, TX, RX, SPI bus error, TX process stop, and RX process stop events, stores the `spi_device`, initializes the mutex and TX work item, preinitializes one-transfer and two-transfer SPI messages, copies `spi->irq` to `netdev->irq`, and delegates to `ks8851_probe_common()`.

Register writes use `ks8851_wrreg16_spi()`. The function builds two little-endian 16-bit words: an operation word with write opcode and byte enables, followed by the value. It sends both in one SPI transfer through the prebuilt one-transfer message.

Register reads use `ks8851_rdreg()`. It writes the read operation into `ks->txd` and then chooses the transfer layout based on `SPI_CONTROLLER_HALF_DUPLEX`. Half-duplex controllers use a two-transfer message: first TX the operation, then RX the payload. Full-duplex controllers use a single transfer of operation plus read bytes and copy the result after the two command bytes. `ks8851_rdreg16_spi()` wraps this helper and returns a CPU-endian 16-bit value.

RX FIFO reads use a two-transfer message. The first transfer sends `KS_SPIOP_RXFIFO`; the second receives the requested frame bytes into the common driver's buffer. This function is called while the common RX path has already set up RX FIFO access through registers.

Transmit is queued. `ks8851_start_xmit_spi()` computes FIFO space needed, checks `queued_len + needed` against cached `tx_space` under `statelock`, stops the netif queue and returns busy when insufficient, otherwise queues the skb and schedules `ks8851_tx_work()`. The worker locks the SPI bus, dequeues packets, toggles `RXQCR_SDA`, writes each TX FIFO frame using `ks8851_wrfifo_spi()`, restores RXQCR, triggers `TXQCR_METFE`, completes skbs with `ks8851_done_tx()`, then refreshes `KS_TXMIR`, subtracts dequeued length from `queued_len`, updates cached `tx_space`, and unlocks.

Removal calls `ks8851_remove_common()`. Driver registration is done with `module_spi_driver(ks8851_driver)`.

## Dependencies

- Linux SPI, netdevice, etherdevice, ethtool, IRQ, cache alignment, CRC32, MII, regulator, and OF net headers.
- `ks8851.h` supplies register definitions, common private state, PM ops, common probe/remove prototypes, and `ks8851_done_tx()`.
- SPI core APIs used include `spi_message_init()`, `spi_message_add_tail()`, controller flags, `struct spi_transfer`, `struct spi_message`, and `spi_sync()`.
- Workqueues are required for `ks8851_tx_work()` because SPI transfers can sleep and the common netdevice transmit callback should not perform the whole TX sequence directly.
- Common driver functions `ks8851_probe_common()` and `ks8851_remove_common()` must be available.

## Integration Points

- Binds to OF compatible string `"micrel,ks8851"` and SPI modalias `"spi:ks8851"`.
- Uses common PM operations through `.pm = &ks8851_pm_ops`.
- Installs SPI callbacks into the shared `struct ks8851_net` for lock/unlock, register read/write, FIFO read/write, start_xmit, and TX work flushing.
- Shares common netdevice, ethtool, MII, EEPROM, regulator, GPIO reset, RX filtering, interrupt, and suspend/resume logic through `ks8851_common.c`.
- Uses `netdev->irq = spi->irq`, so the SPI device must provide an IRQ for the common open path to request.

## Risks

- The SPI lock is a mutex and therefore relies on the common IRQ handler being threaded. Any hard-IRQ use of these callbacks would be invalid.
- `ks8851_rdreg()` has separate half-duplex and full-duplex transfer layouts. Controller flag handling and buffer offsets must remain correct or register reads will silently return wrong values.
- Reusable SPI transfer structures are mutated before each `spi_sync()`. The mutex serializes access; bypassing the lock would corrupt transactions.
- TX queue accounting depends on `calc_txlen()` matching the hardware FIFO cost and worker decrement. Mismatch can stop the queue too early or overrun TX space.
- `ks8851_tx_work()` determines whether a packet is last before writing it, so interrupt-on-completion behavior depends on the queue state at dequeue time.
- SPI errors are logged but most register/FIFO helpers do not propagate errors to callers. Higher-level logic may continue after failed transfers.

## Test and Build Signals

- Build signals include successful compilation against SPI core APIs, common KS8851 exported symbols, and `ks8851.h`.
- Module metadata is `MODULE_DESCRIPTION("KS8851 Network driver")`, `MODULE_LICENSE("GPL")`, `MODULE_ALIAS("spi:ks8851")`, and parameter `message` for verbosity.
- Runtime probe signals include `spi->bits_per_word = 8`, preinitialized SPI messages, valid `spi->irq`, successful common probe chip-id validation, and netdevice registration.
- Functional tests should cover full-duplex and half-duplex SPI controllers, register reads/writes, RX FIFO reads, queued TX and queue stop/wake behavior, SPI bus error interrupt logging, link-change handling, and suspend/resume through common PM ops.
