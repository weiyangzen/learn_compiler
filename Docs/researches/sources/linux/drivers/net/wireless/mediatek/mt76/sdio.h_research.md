# Research: sources/linux/drivers/net/wireless/mediatek/mt76/sdio.h

## Purpose
This header defines the SDIO register map, interrupt bits, mailbox fields, queue-count fields, Connac SDIO version enum, and parsed interrupt structure used by shared mt76 SDIO code.

## Important APIs/Data Structures
Key definitions include `MCR_WHLPCR`, `MCR_WHISR`, `MCR_WHIER`, `MCR_WRDR(p)`, `MCR_WTQCR(x)`, `WHLPCR_IS_DRIVER_OWN`, `WHIER_RX0_DONE_INT_EN`, `WHIER_RX1_DONE_INT_EN`, `WHIER_TX_DONE_INT_EN`, `H2D_SW_INT_READ`, and `H2D_SW_INT_WRITE`. `enum mt76_connac_sdio_ver` distinguishes Connac and Connac2 behavior. `struct mt76s_intr` carries parsed ISR, mailbox, TX quota, and RX length arrays.

## Control Flow
There is no executable control flow. `sdio.c` and `sdio_txrx.c` expand these constants to configure ownership/interrupts, read/write mailbox registers, parse RX packet lengths, and replenish TX quotas.

## Dependencies
The header assumes Linux bit helpers and mt76 SDIO users that understand the hardware register layout. It is included by C files that already provide kernel/MMC context.

## Integration Points
It is the shared contract between chipset-specific IRQ parsers and the common SDIO worker code. `struct mt76s_intr` lets per-device code decode WHISR/WRPLR/WTQCR data while common code handles queue movement.

## Risks
Wrong bit masks or version-specific fields can cause missing interrupts, invalid ownership state, wrong RX aggregation lengths, or quota underflow/overflow.

## Test/Build Signals
Build validates macro users in SDIO objects. Runtime signals include correct interrupt parsing, successful mailbox reads/writes, RX packet lengths matching device data, and stable TX scheduling quotas.
