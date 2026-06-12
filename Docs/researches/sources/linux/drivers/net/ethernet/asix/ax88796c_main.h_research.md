# Research: sources/linux/drivers/net/ethernet/asix/ax88796c_main.h

## Purpose
This header defines the core AX88796C driver contract: driver names, queue thresholds, register addresses, bit masks, private state, per-CPU stats, and TX/RX wire header layouts.

## Important APIs/Data Structures
- `struct ax88796c_device` is the central private state embedded in netdev private data.
- `struct ax88796c_pcpu_stats` stores packet/byte counters and error/drop counters.
- `struct tx_sop_header`, `struct tx_segment_header`, `struct tx_eop_header`, `struct tx_pkt_info`, and `struct rx_header` describe the AX88796C SPI packet framing.
- Register macros cover pages 0 through 7, including MAC, RX/TX bridge, MDIO, EEPROM, SPI, checksum offload, multicast, and wake filters.
- Flow-control and private-flag bits include `AX_FC_*` and `AX_CAP_COMP`.

## Control Flow
The header has no executable control flow, but it shapes runtime behavior by defining the register fields used for reset, RX/TX enable, interrupt masking, checksum offload, MDIO transactions, multicast filter programming, and packet framing.

## Dependencies
It includes Linux netdevice and MII declarations plus `ax88796c_spi.h`, because private state embeds `struct axspi_data`.

## Integration Points
`ax88796c_main.c` uses most device-state, queue, packet header, and register definitions. `ax88796c_ioctl.c` uses flow-control, MDIO, register dump, and private flag definitions. `ax88796c_spi.c` is connected through the embedded SPI state and inline `AX_READ`/`AX_WRITE` wrappers from the SPI header.

## Risks
Many hardware constants are packed into one header, so incorrect bit masks can create data path failures that are hard to localize. The `skb->cb` overlay via `struct skb_data` assumes enough control-buffer space. The exported `ax88796c_no_regs_mask` must stay consistent with register dump length and inaccessible register list parsing.

## Test/Build Signals
Compile-time structure layout and macro use are validated by building the driver. Runtime validation includes correct reset, MDIO, checksum, multicast filtering, and TX/RX header parsing behavior.
