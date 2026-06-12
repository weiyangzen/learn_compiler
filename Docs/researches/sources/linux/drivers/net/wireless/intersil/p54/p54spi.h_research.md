# Research: sources/linux/drivers/net/wireless/intersil/p54/p54spi.h

## Purpose
This header defines SPI register addresses, interrupt bits, DMA control constants, limits, and private state for the p54 SPI front end.

## Important APIs/data structures
Important constants include SPI address registers (`SPI_ADRS_*`), control/status bits (`SPI_CTRL_STAT_*`), DMA enable bits, host/target interrupt bits, `SPI_HOST_INTS_DEFAULT`, `SPI_TIMEOUT`, `SPI_MAX_TX_PACKETS`, `SPI_MAX_PACKET_SIZE`, and `TARGET_BOOT_SLEEP`. Structures are `struct p54s_dma_regs`, `struct p54s_tx_info`, and `struct p54s_priv`.

## Control flow
The header has no executable flow. `p54spi.c` uses these definitions to perform SPI read/write transactions, upload firmware through DMA windows, wake/sleep the target, acknowledge interrupts, and maintain pending TX frames.

## Dependencies
It depends on Linux mutex/list declarations, mac80211 types, and `p54.h`. The private structure embeds `struct p54_common` first to satisfy common/bus-private layout expectations.

## Integration points
`struct p54s_priv` stores the SPI device, work item, mutex, firmware completion, TX spinlock/list, firmware state, and firmware handle used by the SPI transport and common callbacks.

## Risks
Register addresses and bit definitions are device ABI. Incorrect limits such as `SPI_MAX_PACKET_SIZE` can break firmware upload or frame transfer. The TX list node is embedded in per-SKB p54 TX metadata, so size/layout assumptions must remain coordinated with `struct p54_tx_info`.

## Test/build signals
Build signals are successful compilation of `p54spi.c` with SPI and p54 common support. Runtime signals include expected host interrupt bits, successful firmware boot, DMA write/read readiness, and stable TX pending list handling.
