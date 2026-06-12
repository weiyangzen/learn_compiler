# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_hif_dpmaif_tx.h

## Purpose
This header defines the DPMAIF transmit descriptor ABI and exported TX control functions for the t7xx data path. It is the contract between TX implementation, DPMAIF queue management, and netdev-facing callers.

## Important APIs/data structures
`struct dpmaif_drb` is the hardware uplink descriptor. Its header contains length, continuation, and descriptor type fields. Payload descriptors carry low/high DMA address words; message descriptors carry channel, checksum, network type, and count fields. `struct dpmaif_drb_skb` is software-only state that links a DRB to an SKB, DMA address, length, ring index, and flags for message, fragment, and final descriptor state. The exported functions cover sending SKBs, TX kthread lifecycle, queue allocation/free, IRQ completion, stop, and clear.

## Control flow
The header does not implement behavior. It defines the descriptors that `t7xx_hif_dpmaif_tx.c` fills before notifying hardware and later consults while releasing DMA mappings and SKBs after hardware completion.

## Dependencies
It depends on Linux bit, SKB, and type definitions plus `t7xx_hif_dpmaif.h` for the shared DPMAIF controller and queue types.

## Integration points
`DPMAIF_TX_DEFAULT_QUEUE` is used by `t7xx_netdev.c` for normal packet transmit. Descriptor fields are consumed by the DPMAIF hardware and by the TX release logic. Function prototypes are called by DPMAIF core setup/teardown and interrupt dispatch.

## Risks
The descriptor layout is hardware-sensitive; field width or endian mistakes can make hardware read invalid DMA addresses or packet lengths. `dpmaif_drb_skb` bitfields assume indices fit in 13 bits, matching the 6144-entry DRB list used by the implementation.

## Test/build signals
Compilation of TX users validates prototypes and structure visibility. Runtime confidence comes from successful TX DMA, correct queue full/available callbacks, and no descriptor parsing errors in the TX completion path.
