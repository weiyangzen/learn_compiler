# Research: sources/linux/drivers/net/ethernet/oa_tc6.c

## Purpose
`oa_tc6.c` is a reusable OPEN Alliance 10BASE-T1x MAC-PHY Serial Interface library for Ethernet devices connected over SPI. It provides exported helpers for MAC-PHY register access, PHY/MDIO setup, SPI data chunk transfer, transmit skb submission, receive frame reconstruction, and lifecycle management for client MAC-PHY drivers.

## Important APIs/Data Structures
The central object is `struct oa_tc6`, containing SPI and netdev pointers, internal PHY/MDIO state, control/data SPI buffers, a mutex for control transfers, a spinlock for transmit skb handoff, a kthread plus wait queue, one waiting TX skb, one ongoing TX skb, an in-progress RX skb, TX credits, RX chunk count, interrupt state, and overflow state.

Exported APIs are `oa_tc6_init`, `oa_tc6_exit`, `oa_tc6_read_registers`, `oa_tc6_read_register`, `oa_tc6_write_registers`, `oa_tc6_write_register`, `oa_tc6_zero_align_receive_frame_enable`, and `oa_tc6_start_xmit`. The file defines OA-TC6 control and data header/footer fields, standard register addresses, chunk sizes, maximum TX chunks, and Clause 22/Clause 45 MDIO address mapping constants.

## Control Flow
Control register access builds a 32-bit big-endian OA-TC6 control header with odd parity, optionally appends write data, performs a synchronous SPI transfer, validates the echoed reply, and copies read data back. Multi-register operations are serialized by `spi_ctrl_lock` and limited to `OA_TC6_CTRL_MAX_REGISTERS`.

Initialization allocates buffers, configures SPI realtime behavior, software-resets the MAC-PHY, unmasks error interrupts, verifies direct PHY register access, registers an internal MDIO bus, attaches the PHY, enables data transfer synchronization, reads initial TX/RX buffer status, starts a FIFO-scheduled SPI kthread, requests the MAC-PHY IRQ, and sends an initial empty data chunk to deassert reset-related IRQ state.

Data transfer is driven by `oa_tc6_spi_thread_handler`. The thread wakes on an interrupt, a waiting TX skb with credits, or stop request. It prepares SPI data chunks from the ongoing/waiting skb up to available TX credits, adds empty chunks when RX chunks must be drained or an interrupt needs service, performs SPI transfer, processes each received footer, updates credits/RX availability, handles extended status, reconstructs RX frames from start/end offsets, and wakes the netdev queue when the single waiting skb slot becomes free.

## Dependencies
The file depends on SPI core synchronous transfer APIs, Linux netdev/skbuff APIs, PHYLIB, MDIO bus registration, kthreads, wait queues, IRQ handling, bitfield helpers, polling helpers, and Ethernet protocol helpers. It expects a client driver to own the `net_device` and call exported lifecycle and transmit helpers.

## Integration Points
Client drivers call `oa_tc6_init(spi, netdev)` during probe and save the returned handle, call `oa_tc6_start_xmit` from their `ndo_start_xmit`, and call `oa_tc6_exit` during remove. PHY integration is internal: `oa_tc6_phy_init` registers a synthetic MDIO bus backed by SPI register access and connects the discovered internal PHY with `PHY_INTERFACE_MODE_INTERNAL`. MAC-PHY IRQs wake the SPI data thread rather than doing transfer work in interrupt context.

## Risks
The TX path has only one waiting skb plus one ongoing skb; callers must respect queue stop/wake behavior or they will see `NETDEV_TX_BUSY`. The data thread returns on nonrecoverable device errors, so a higher-level driver may need reset/recovery strategy. Extended status currently treats loss-of-frame, header, RXD-header-bad, and config-unsync as nonrecoverable; TODO comments note future handling. RX reconstruction assumes footer offsets are trustworthy after validation, and overflow recovery drops an in-progress skb until a new start marker arrives. Control transfer reply validation is strict and can expose SPI corruption or endian/parity bugs quickly.

## Test/Build Signals
Build signals include successful symbol export and compilation with SPI, PHYLIB, MDIO, and net core support. Runtime signals include successful MAC-PHY reset completion, `STDCAP_DIRECT_PHY_REG_ACCESS`, MDIO bus registration, PHY discovery, IRQ request, and the first empty data transfer clearing IRQ state. Functional testing should cover register reads/writes, Clause 22 and supported Clause 45 access, TX credit exhaustion, RX chunks split across multiple footers, RX overflow status, queue wakeups, and link status reporting through the attached PHY.
