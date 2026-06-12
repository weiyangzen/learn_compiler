# Research: sources/linux/drivers/net/ethernet/intel/libeth/rx.c

## Purpose
`libeth/rx.c` implements base libeth Rx buffer-queue setup and packet-type hash metadata helpers. It creates page pools with libeth-specific headroom/truesize rules, destroys them, provides a slow recycle helper, and converts parsed packet-type fields into XDP RSS hash-type flags.

## Important APIs/Data Structures
- Exported APIs: `libeth_rx_fq_create()`, `libeth_rx_fq_destroy()`, `libeth_rx_recycle_slow()`, `libeth_rx_pt_gen_hash_type()`.
- Internal sizing helpers: `libeth_rx_hw_len_mtu()`, `libeth_rx_hw_len_truesize()`, `libeth_rx_page_pool_params()`, and `libeth_rx_page_pool_params_zc()`.
- Uses `struct libeth_fq`, `struct libeth_fqe`, `struct page_pool_params`, `netmem_ref`, and `struct libeth_rx_pt`.
- Lookup arrays map libeth packet-type enums to XDP RSS type bits.

## Control Flow
FQ creation builds page-pool params from queue count, NUMA node, netdev, NAPI, DMA direction, and XDP/header-split mode. It calculates offset, max length, buffer length, and truesize based on queue type (`MTU`, `SHORT`, or `HDR`) and header-split/zerocopy mode. It creates the page pool, allocates FQE storage, registers the pool for XDP, and stores both in `fq`; failures unwind allocations. Destroy unregisters from XDP, frees FQEs, and destroys the page pool. Packet-type hash generation ORs lookup-table values into `pt->hash_type`.

## Dependencies
- Includes `<net/libeth/rx.h>` and exports in the `LIBETH` namespace.
- Depends on page_pool, XDP page-pool registration, SKB sizing macros, netmem, and kernel allocation helpers.

## Integration Points
- Driver Rx queue setup can call `libeth_rx_fq_create()` to get libeth-standard page-pool-backed buffer queues.
- `libeth_xdp` uses `libeth_rx_recycle_slow()` for XDP exception cleanup.
- `libie/rx.c` provides Intel-specific hardware packet-type LUT entries compatible with `struct libeth_rx_pt`.

## Risks
- Buffer length/truesize calculations must respect MTU, page size, headroom, hardware stride, and max descriptor length; mistakes can cause DMA overruns or inefficient page use.
- Header-split/zerocopy mode requires separate header buffers and zero stack overhead for data buffers.
- `xdp_reg_page_pool()` failures require full cleanup, and callers must not destroy an uncreated FQ.

## Test/Build Signals
- Compile validates the `LIBETH` exported symbols and page-pool APIs.
- Runtime signals include successful queue creation/destruction, XDP page-pool registration, no Rx allocation leaks on failure, and correct RSS hash type values passed to XDP metadata.
