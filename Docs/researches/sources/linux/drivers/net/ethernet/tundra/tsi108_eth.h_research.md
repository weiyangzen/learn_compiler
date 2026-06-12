# Research: sources/linux/drivers/net/ethernet/tundra/tsi108_eth.h

## Purpose
This header defines the hardware contract for the Tundra Tsi108 Gigabit Ethernet controller. It provides register offsets, bit masks, endian-aware MMIO helper macros, interrupt/status definitions, receive filter controls, and DMA descriptor layouts used by the matching Ethernet driver.

## Important APIs/Data Structures
The exported API is macro-based: `TSI_WRITE`, `TSI_READ`, `TSI_WRITE_PHY`, and `TSI_READ_PHY` access `data->regs` and `data->phyregs` with big-endian `out_be32`/`in_be32`. Register definitions cover MAC configuration, MII management, statistics counters, interrupt status/mask, Tx/Rx queue setup, hash filtering, queue pointers, thresholds, and error reporting. `tx_desc` and `rx_desc` are 32-byte-aligned big-endian descriptor layouts with buffer/next addresses, VLAN fields, lengths, ownership bits, interrupt bits, and status/error bits such as `TSI108_TX_OWN`, `TSI108_TX_OK`, `TSI108_RX_OWN`, `TSI108_RX_BAD`, and `TSI108_RX_CRC`.

## Control Flow
The file contains no executable control flow beyond register access macros. Its intended runtime flow is driven by the C driver: configure `TSI108_MAC_CFG*`, program Tx/Rx queue descriptor pointers through `TSI108_EC_*Q_PTR*`, start queues with `TSI108_EC_TXCTRL_GO` or `TSI108_EC_RXCTRL_GO`, process interrupts from `TSI108_EC_INTSTAT`, and recycle descriptors according to the owner bits.

## Dependencies
The header includes only `<linux/types.h>` but assumes users also provide big-endian I/O helpers and a local `data` pointer with `regs` and `phyregs` members. Descriptor fields use fixed-width Linux integer types and rely on the hardware's big-endian byte order.

## Integration Points
The integration surface is the Tsi108 Ethernet driver and platform glue that map the MAC and PHY register windows. The descriptor definitions are shared between the driver's DMA ring allocator, transmit path, receive path, interrupt handler, and statistics collection. Receive mode setup uses the station, broadcast, multicast, unicast, and hash-filter bits defined here.

## Risks
The macros implicitly reference a variable named `data`, so misuse outside the expected driver context will fail or access the wrong MMIO region. The descriptor layouts explicitly assume big-endian ordering and 32-byte alignment; changing field types or packing would risk DMA breakage. Interrupt and status masks overlap with hardware-specific semantics, so generic refactors could silently alter queue restart or error handling behavior.

## Test/Build Signals
This header is validated indirectly by compiling the Tsi108 Ethernet driver that includes it. Useful build signals include undefined symbol errors for `in_be32`/`out_be32`, structure alignment warnings, and any driver compile failures around `tx_desc`/`rx_desc` field access. Runtime validation requires transmit, receive, VLAN, interrupt, hash-filter, and statistics-counter exercise on Tsi108 hardware or an accurate simulator.
