# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfd3/rings.c

## Purpose
This file provides NFD3 ring allocation, reset, free, XDP buffer allocation/free, TX descriptor debug printing, and the `nfp_nfd3_ops` datapath operations table. It binds the NFD3 datapath functions from `dp.c` and `xsk.c` into the generic NFP net datapath framework.

## Important APIs/Data Structures
- Internal helpers include `nfp_nfd3_tx_ring_alloc()`, `nfp_nfd3_tx_ring_reset()`, `nfp_nfd3_tx_ring_free()`, `nfp_nfd3_tx_ring_bufs_alloc()`, `nfp_nfd3_tx_ring_bufs_free()`, and `nfp_nfd3_print_tx_descs()`.
- `nfp_nfd3_xsk_tx_bufs_free()` drains outstanding AF_XDP/XDP TX buffers during reset.
- `NFP_NFD3_CFG_CTRL_SUPPORTED` enumerates firmware control capabilities supported by this datapath.
- `const struct nfp_dp_ops nfp_nfd3_ops` is the exported operations table.

## Control Flow
- TX ring allocation sets descriptor count, allocates coherent descriptor memory, allocates software TX buffers, and configures XPS for normal TX queues.
- TX ring reset drains outstanding normal SKB descriptors or XDP/XSK descriptors, unmaps DMA, frees SKBs or XSK buffers, clears descriptor memory, resets host and firmware pointer mirrors, and resets the netdev TX queue.
- XDP TX buffer allocation preallocates RX-style page buffers for XDP rings; free unmaps and releases them.
- Descriptor printing iterates all descriptors and annotates host/device read/write pointers plus SKB/XDP/DMA state.
- `nfp_nfd3_ops` registers the datapath callbacks, capability mask, descriptor requirements, and 40-bit DMA mask.

## Dependencies
- Includes `seq_file`, `../nfp_net.h`, `../nfp_net_dp.h`, `../nfp_net_xsk.h`, and `nfd3.h`.
- Uses DMA coherent allocation/free, netdev XPS and queue reset APIs, page freeing, AF_XDP completion helpers, and NFP ring pointer macros.
- Depends on datapath functions declared in `nfd3.h` and implemented in `dp.c`/`xsk.c`.

## Integration Points
- The generic NFP net device setup selects `nfp_nfd3_ops` for NFD3 firmware/datapath operation.
- Ring lifecycle hooks are invoked during datapath open/close/reconfiguration.
- Debug descriptor printing integrates with NFP seq_file/debug paths.

## Risks
- Reset must be idempotent and assumes the device is stopped; running it while hardware can still write completions would race DMA and pointer cleanup.
- Normal TX and XDP/XSK rings use different buffer ownership rules. Mixing `is_xdp`, `xsk_pool`, and `is_xsk_tx` handling can leak buffers or double-complete XSK descriptors.
- `nfp_nfd3_tx_ring_bufs_free()` returns on the first empty frag, assuming contiguous allocation state.
- Capability mask changes directly affect advertised features and must align with firmware support.

## Test/Build Signals
- Build signal is successful export of `nfp_nfd3_ops` with all callbacks resolved.
- Runtime signals include successful interface open/close, descriptor count changes, XDP attach/detach, AF_XDP pool attach, and clean queue reset without DMA leaks.
- Debug signals include coherent descriptor dumps with sensible H_RD/H_WR/D_RD/D_WR annotations.
