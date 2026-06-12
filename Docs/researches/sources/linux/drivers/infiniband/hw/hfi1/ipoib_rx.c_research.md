# Research: sources/linux/drivers/infiniband/hw/hfi1/ipoib_rx.c

## Purpose
`ipoib_rx.c` provides the HFI1 IPoIB receive-side helpers. It builds Linux `sk_buff` instances from received IPoIB packet data and initializes or destroys the shared HFI1 netdev receive queue infrastructure used by accelerated IPoIB devices.

## Important APIs and Data Structures
- `hfi1_ipoib_prepare_skb()` is the main exported helper in this file. It allocates an SKB sized for the IPoIB encapsulation plus payload, copies packet bytes, sets protocol metadata, and pulls the IPoIB encapsulation header.
- `copy_ipoib_buf()` sets `skb->protocol`, appends payload data, sets the pseudo MAC header location, and advances the data pointer past `HFI1_IPOIB_ENCAP_LEN`.
- `prepare_frag_skb()` allocates larger packets using the NAPI fragment cache, wraps the fragment with `build_skb()`, and reserves `HFI1_IPOIB_SKB_PAD`.
- `hfi1_ipoib_rxq_init()` and `hfi1_ipoib_rxq_deinit()` attach and detach the shared HFI1 netdev RX resources for a netdevice.
- `struct hfi1_netdev_rxq` supplies the NAPI object used for allocation context.

## Control Flow
- For each received packet, `hfi1_ipoib_prepare_skb()` computes `skb_size = size + HFI1_IPOIB_ENCAP_LEN`.
- Small packets use `napi_alloc_skb()` directly, while larger packets use `prepare_frag_skb()` to avoid high-order allocation pressure.
- After allocation, the raw data is copied into the SKB, protocol is read from the incoming buffer, and the IPoIB encapsulation bytes are pulled from the front.
- RX queue initialization first calls `hfi1_netdev_rx_init()` and then initializes AIP RSM programming with `hfi1_init_aip_rsm()`.
- RX queue teardown reverses the setup order by deinitializing AIP RSM and destroying shared netdev RX state.

## Dependencies
- Includes `netdev.h` for HFI1 RX queue state and `ipoib.h` for IPoIB constants and private accessors.
- Uses Linux SKB/NAPI allocation helpers: `napi_alloc_skb()`, `napi_alloc_frag()`, `build_skb()`, and `skb_put_data()`.
- Integrates with HFI1 netdev RX setup in `netdev_rx.c`.
- Relies on HFI1 AIP RSM helpers declared outside this file.

## Integration Points
- The receive interrupt/NAPI path can call `hfi1_ipoib_prepare_skb()` after hardware packet classification has selected a netdev RX queue.
- `ipoib_main.c` calls `hfi1_ipoib_rxq_init()` during RDMA netdev setup and `hfi1_ipoib_rxq_deinit()` from the netdevice destructor.
- The SKB layout produced here must match what upper IPoIB networking code expects after the IPoIB encapsulation is stripped.

## Risks
- `copy_ipoib_buf()` reads the protocol from the beginning of `data`; callers must ensure the buffer includes a complete IPoIB encapsulation header.
- Fragment allocation fallback uses `napi_alloc_skb(napi, size)` rather than the padded `skb_size`, so callers depend on the initial allocation path and packet sizing being correct.
- Incorrect `HFI1_IPOIB_PSEUDO_LEN` or `HFI1_IPOIB_ENCAP_LEN` definitions would corrupt SKB header offsets.
- RX initialization has a partial setup hazard: if RSM initialization after `hfi1_netdev_rx_init()` failed, this function has no local cleanup path because the called RSM helper has no checked return in this source.

## Test and Build Signals
- Build signals are unresolved IPoIB constants, SKB helper signatures, or missing HFI1 netdev/RSM functions.
- Runtime signals include successful SKB allocation under NAPI, correct protocol delivery to the network stack, and no packet drops due to allocation failure under large MTU traffic.
- Useful stress cases are small packets, jumbo IPoIB packets, allocation pressure, and repeated netdevice create/destroy cycles.
