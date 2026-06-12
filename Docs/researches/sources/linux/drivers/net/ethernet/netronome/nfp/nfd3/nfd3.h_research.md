# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfd3/nfd3.h

## Purpose
This header defines the NFD3 TX descriptor format, software TX buffer descriptor, datapath function prototypes, and the conditional IPsec TX hook for the NFP NFD3 datapath.

## Important APIs/Data Structures
- TX descriptor bit definitions include `NFD3_DESC_TX_EOP`, `NFD3_DESC_TX_OFFSET_MASK`, `NFD3_DESC_TX_MSS_MASK`, and host TX flags such as checksum, VLAN, LSO, encapsulation, and outer IPv4 checksum bits.
- `struct nfp_nfd3_tx_desc` is the packed hardware descriptor with DMA address, length, packet offset/EOP, MSS, LSO header length, flags, L3/L4 offsets or VLAN tag, and total data length.
- `struct nfp_nfd3_tx_buf` tracks software state for normal SKB TX, XDP page frags, or AF_XDP buffers plus DMA address, fragment index or XSK marker, packet count, and real length.
- Prototypes cover RX checksum/metadata parsing, TX completion, NAPI polling, SKB TX, control TX/RX polling, RX freelist refill, AF_XDP poll/free, and IPsec TX setup.

## Control Flow
The header has no runtime flow except the conditional `nfp_nfd3_ipsec_tx()` stub:
- With `CONFIG_NFP_NET_IPSEC` disabled, the inline stub does nothing.
- With IPsec enabled, `ipsec.c` provides the real descriptor flag setup.

## Dependencies
- Forward declares `struct sk_buff` and `struct net_device`.
- Requires NFP datapath types such as `struct nfp_net_dp`, `struct nfp_net_r_vector`, TX/RX rings, RX descriptors, and metadata parsed structs from including translation units.
- Uses kernel bit macros and endian types through broader include context.

## Integration Points
- Included by `dp.c`, `rings.c`, `xsk.c`, and `ipsec.c`.
- The descriptor and software buffer layouts are shared between normal SKB TX, XDP TX, AF_XDP TX, TX completion, ring reset, and debug printing.
- `nfp_nfd3_ops` in `rings.c` references the functions declared here.

## Risks
- `struct nfp_nfd3_tx_desc` is firmware ABI. Field order, packing, endian conversion, and bit assignments must not drift.
- `struct nfp_nfd3_tx_buf` uses unions for SKB, XDP frag, and XSK buffer state; consumers must know which ring mode is active.
- IPsec behavior changes at compile time, so call sites must tolerate a no-op hook.

## Test/Build Signals
- Build signals include successful compilation of all NFD3 files under configurations with and without IPsec.
- Runtime signals include valid TX descriptors for normal, gather, TSO, VLAN, XDP, and AF_XDP packets.
- Debug output from `rings.c` descriptor printing can verify descriptor fields and ring pointers.
