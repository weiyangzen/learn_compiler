# Research: sources/linux/drivers/net/ethernet/broadcom/bcm4908_enet.h

## Purpose

`bcm4908_enet.h` defines the BCM4908 Ethernet block register layout and DMA descriptor bit masks used by `bcm4908_enet.c`. It is a hardware contract header, not an independent implementation unit.

## Important APIs and Data Structures

- ENET top-level offsets include control, MIB control, RX error mask, max packet size, IRQ enable/status, GMAC status, overflow counter, FIFO flush, backpressure, TX CRC control, MIB, UMAC, and DMA base regions.
- DMA controller offsets define global controller configuration, flow-control thresholds, channel reset/debug/status/mask, channel configuration blocks, and state RAM blocks for RX channel 0 and TX channel 1.
- Per-channel offsets define channel enable/halt, interrupt status/mask bits, max burst, descriptor base pointer, state data, descriptor length/status, and current buffer pointer.
- Descriptor bit masks define append-CRC, Broadcom tag append, priority, wrap, SOP/EOP, ownership, buffer length encoding, multicast, and FPM-use bits.

## Control Flow

The header shapes `bcm4908_enet.c` control flow by assigning RX to DMA channel 0 and TX to channel 1 through base offsets. Probe/open code allocates rings, then writes descriptor base pointers into state RAM offsets. Open/reset code clears controller/channel configuration and state RAM fields, enables `ENET_DMA_CTRL_CFG_MASTER_EN`, and uses channel enable bits to start RX/TX. IRQ code acknowledges and masks per-channel interrupt status bits. TX/RX paths set and inspect descriptor control bits such as OWN, SOP, EOP, WRAP, APPEND_CRC, and encoded length.

## Dependencies

The header itself has no includes beyond its guard and relies on standard integer types being available where used. Its constants are consumed by `bcm4908_enet.c` together with Linux MMIO helpers and `unimac.h`.

## Integration Points

- `bcm4908_enet.c` uses these offsets for all ENET and DMA register access.
- UMAC access is reached by adding `ENET_UNIMAC` to offsets from `unimac.h`.
- DMA ring descriptors in the C file use `DMA_CTL_*` masks to communicate ownership, packet boundaries, length, wrapping, and CRC insertion to hardware.
- Interrupt handlers use `ENET_DMA_CH_CFG_INT_*` masks for RX/TX channel events.

## Risks

- Incorrect offsets or bit masks would directly corrupt MMIO programming and can disable DMA, miss interrupts, or misinterpret descriptors.
- Length encoding uses a shifted field; callers must always mask and shift consistently.
- Descriptor ownership polarity is hardware-defined: software sets OWN and hardware clears it, so any inversion breaks both RX and TX completion.
- The header exposes only two DMA channels as RX/TX aliases in the driver; future hardware variants with different channel assignment would need corresponding changes.
- Register constants do not include type safety, so accidental use of top-level offsets as per-channel offsets is possible.

## Test and Build Signals

Build validation is successful compilation of `bcm4908_enet.c` with no missing constants. Runtime validation is indirect: DMA reset/init writes expected state RAM, interrupts acknowledge and reenable correctly, RX descriptors return with OWN cleared and valid lengths, TX descriptors complete, FIFO flush and MIB clear operations do not hang, and GMAC status configuration produces working packet flow.
