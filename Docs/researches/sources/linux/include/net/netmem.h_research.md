# Research: sources/linux/include/net/netmem.h

## Purpose
Defines the abstract `netmem_ref` representation used by networking memory paths to handle either ordinary pages or network I/O vectors, including page-pool access, reference counts, DMA metadata, and devmem checks.

## Important APIs/Data Structures
`struct netmem_desc` overlays page-like metadata for page-pool-backed memory. `struct net_iov` and `struct net_iov_area` represent non-page networking I/O memory with owner area, index, refcount, DMA address, page-pool pointer, and type. `netmem_ref` is a bitwise unsigned long tagged by `NET_IOV`. Helpers test whether a ref is a net_iov, convert between page/net_iov/netmem, derive page-pool descriptors, get refcounts and PFNs, fetch addresses, DMA addresses, page-pool refs, preferred NUMA status, compound heads, pfmemalloc state, get/put refs, DMA unmap metadata, and devmem status.

## Control Flow
Networking code receives or allocates memory as a `netmem_ref`, tests its tag, then uses conversion helpers to access either page or net_iov metadata. Page-pool paths fetch pool pointers and refcount storage through common helpers. DMA cleanup uses netmem-aware unmap macros and functions so ordinary pages and I/O vectors can share call sites.

## Dependencies
Depends on `struct page`, page pool internals, DMA mapping helpers, bitwise sparse annotations, compile-time offset assertions, memory providers, NUMA page helpers, and optional devmem TCP support.

## Integration Points
Integrates page-pool networking buffers, skb/page users, devmem-backed receive paths, and DMA unmap logic behind a tagged reference abstraction.

## Risks
The low tag bit must not collide with valid page pointers; conversion helpers contain VM_BUG_ON checks but misuse can corrupt memory. Overlay offset assertions are critical to keep page and netmem descriptor fields aligned. Devmem and net_iov paths may lack ordinary `struct page` semantics, so callers must not blindly convert without checking.

## Test/Build Signals
Build signals include sparse bitwise checks and compile-time offset assertions. Runtime signals include correct refcount changes, DMA unmap behavior, page-pool recycling, and safe devmem detection for net_iov-backed buffers.
