# Research: sources/linux/drivers/net/ethernet/qualcomm/qca_spi.c

## Purpose
This file implements the QCA7000 Ethernet-over-SPI network driver. It presents a netdev, frames Ethernet packets with the QCA7K serial format, moves data over SPI, manages a synchronization/reset state machine, handles device interrupts in a kernel thread, and exposes module parameters for SPI speed, burst length, pluggability, and write verification.

## Important APIs/Data Structures
- `struct qcaspi` from `qca_spi.h` is the private netdev/SPI state.
- Module parameters are `qcaspi_clkspeed`, `qcaspi_burst_len`, `qcaspi_pluggable`, and `wr_verify`.
- SPI transfer helpers include `qcaspi_write_burst()`, `qcaspi_write_legacy()`, `qcaspi_read_burst()`, `qcaspi_read_legacy()`, and `qcaspi_tx_cmd()`.
- Packet paths are `qcaspi_tx_frame()`, `qcaspi_transmit()`, `qcaspi_receive()`, and `qcaspi_netdev_xmit()`.
- Lifecycle and integration functions include `qcaspi_spi_thread()`, `qcaspi_intr_handler()`, netdev open/close/init/uninit/timeout callbacks, `qca_spi_probe()`, and `qca_spi_remove()`.

## Control Flow
Probe validates DT and module parameters, sets SPI mode/speed, allocates a netdev, initializes QCA private state, requests an initially disabled IRQ, assigns a MAC address, optionally checks the device signature, registers the netdev, and creates debugfs. Opening the netdev starts the SPI thread, initializes the frame decoder, and enables IRQ. IRQs set a flag and wake the thread. The thread handles sync/reset, interrupt cause processing, RX packet reads, TX ring draining, and carrier/queue state. TX netdev xmit prepends/appends QCA framing, queues the skb in a bounded ring, and wakes the thread.

## Dependencies
The file depends on Linux SPI, netdevice, kthread, IRQ, OF, skb, module parameter, and Ethernet helper APIs. It uses low-level register helpers from `qca_7k.c`, shared framing from `qca_7k_common.c`, and debug/ethtool setup from `qca_debug.c`.

## Integration Points
The SPI driver matches DT compatible `qca,qca7000` and SPI ID `qca7000`. It integrates with Linux networking through `qcaspi_netdev_ops`, with ethtool/debugfs through `qca_debug.c`, and with QCA hardware through internal/external SPI command formats.

## Risks
The thread, IRQ, and netdev TX path share flags and ring state; lock ordering is important around `netif_tx_lock_bh()` and kthread parking. Sync recovery flushes queued TX packets and can drop traffic during reset. Device-reported buffer availability is treated as invalid if above fixed hardware limits, which protects against SPI noise but can trigger retries. Legacy mode has separate SPI transfer semantics and a TODO for GPIO reset. Probe requires a DT node and rejects invalid module parameter ranges.

## Test/Build Signals
Build with QCA SPI support. Runtime signals include successful `qca,qca7000` probe, valid signature when non-pluggable, carrier becoming active after CPU-on interrupt, RX/TX counters increasing under traffic, no persistent `"spi error"` or bad-signature stats, and clean netdev close/remove without a running thread.
