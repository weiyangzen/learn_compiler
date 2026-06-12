# Research: sources/linux/drivers/net/ethernet/moxa/moxart_ether.h

## Purpose
`moxart_ether.h` defines the hardware contract and private state layout used by the MOXART Ethernet driver. It contains descriptor offsets, descriptor bit fields, ring sizing, buffer sizing, MAC/PHY register offsets, interrupt and control bit masks, counter masks, and `struct moxart_mac_priv_t`.

## Important APIs/data structures
Important descriptor definitions include `TX_REG_OFFSET_DESC*`, `RX_REG_OFFSET_DESC*`, `TX_DESC0_DMA_OWN`, `RX_DESC0_DMA_OWN`, first/last/end descriptor flags, frame length masks, and Rx error bits.

Ring and buffer constants include `TX_DESC_NUM`, `RX_DESC_NUM`, `TX_NEXT()`, `RX_NEXT()`, `TX_BUF_SIZE`, `RX_BUF_SIZE`, and `TX_WAKE_THRESHOLD`. Compile-time guards reject buffer sizes that exceed the hardware descriptor size mask.

`struct moxart_mac_priv_t` stores all per-netdev state: platform device, MMIO base, cached register values, NAPI, netdev pointer, Rx and Tx descriptor DMA bases, per-entry DMA mappings, buffer storage, ring heads/tails, Tx lock, Tx lengths, and Tx SKB pointers.

## Control flow
This header has no executable control flow. Its macros are consumed by `moxart_ether.c` to lay out descriptor memory, advance rings, program MAC registers, test interrupt status, configure receive mode, and maintain private driver state.

## Dependencies
The header assumes Linux kernel types such as `struct platform_device`, `void __iomem`, `struct napi_struct`, `struct net_device`, `dma_addr_t`, `spinlock_t`, and `struct sk_buff` are available through the including C file's kernel headers.

## Integration points
The header is the only local include used by the MOXART driver implementation. It bridges the C driver to the MOXART MAC hardware register and descriptor layout. Register constants such as `REG_MAC_CTRL`, `REG_INTERRUPT_STATUS`, `REG_TXR_BASE_ADDRESS`, and `REG_RXR_BASE_ADDRESS` are the hardware integration surface.

## Risks
Any incorrect bit mask or register offset directly changes hardware programming. Descriptor offsets and ring sizes must match the controller's DMA engine expectations. The `tx_buf` array is sized with `RX_DESC_NUM`; this is harmless only because the current Tx and Rx descriptor counts are equal.

The buffer-size compile-time checks protect against descriptor mask overflow, but they do not enforce Ethernet MTU policy at runtime. Driver code must still avoid queuing frames that exceed the fixed buffer model.

## Test/build signals
Build signals include clean compilation of `moxart_ether.c` with all referenced macros and fields defined, and no preprocessor error from `TX_BUF_SIZE` or `RX_BUF_SIZE` exceeding hardware limits.

Runtime signals indirectly validate this header through successful reset, descriptor setup, Tx/Rx DMA operation, interrupt decoding, multicast filter programming, and accurate basic netdev counters.
