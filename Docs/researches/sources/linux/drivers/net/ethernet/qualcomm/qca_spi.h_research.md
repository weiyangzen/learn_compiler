# Research: sources/linux/drivers/net/ethernet/qualcomm/qca_spi.h

## Purpose
This header defines constants and private state for the QCA7000 SPI netdev driver.

## Important APIs/Data Structures
- Driver identity constants include `QCASPI_DRV_VERSION` and `QCASPI_DRV_NAME`.
- Hardware/sync constants include `QCASPI_GOOD_SIGNATURE`, TX ring limits, RX frame count, sync states, reset timeout, and sync event IDs.
- `struct tx_ring` stores queued skb pointers, head/tail indices, byte size, and entry count.
- `struct qcaspi_stats` contains ethtool/debug counters.
- `struct qcaspi` ties together netdev, SPI device, SPI thread, TX ring, stats, RX buffer, sync state, frame decoder, RX skb, flags, reset count, debugfs root, legacy mode, and burst length.

## Control Flow
The header has no executable flow. It defines state interpreted by `qca_spi.c`, `qca_7k.c`, and `qca_debug.c`.

## Dependencies
It includes Linux netdevice, scheduler, skb, SPI, and type headers plus `qca_7k_common.h` for the frame decoder handle.

## Integration Points
`qca_spi.c` allocates this private structure with `alloc_etherdev()`. `qca_7k.c` uses it for SPI register access and sync/stat updates. `qca_debug.c` reads it for debugfs, stats, register dumps, and ring configuration.

## Risks
The ethtool stats string order in `qca_debug.c` must match `struct qcaspi_stats`. TX ring size and byte accounting enforce hardware buffer limits; corrupt indices could block TX. The `flags` bitfield coordinates IRQ, reset, and thread work, so new flags must avoid collisions with existing `SPI_INTR` and `SPI_RESET` users.

## Test/Build Signals
Compile-time coverage comes from all QCA SPI-related files. Runtime validation includes correct debug stats, bounded ring operation, successful sync transitions, and correct SPI legacy/burst behavior.
