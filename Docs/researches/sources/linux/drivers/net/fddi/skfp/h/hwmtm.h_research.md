# Research: sources/linux/drivers/net/fddi/skfp/h/hwmtm.h

## Purpose
This header defines the hardware-module interface for SKFP tag-mode operation. It provides DMA synchronization defaults, receive-mode commands, frame-status bits, SMT buffer pool and HWM runtime structures, debug macros, descriptor access macros, receive refill helpers, and HWM error codes.

## Important APIs/Data Structures
`struct s_mbuf_pool` owns or points to the SMT mbuf pool and its free list. `struct hwm_r` tracks receive assembly length and current mbuf position. `struct hw_modul` is the main HWM state block, containing the mbuf pool, descriptor area pointer, pass-through flags for SMT/NSA/direct-beacon/LLC promisc traffic, queued LLC RX frames, queued SMT TX mbufs, ISR flags, current transmit frame state, and receive error counters.

Macros include `DRV_BUF_FLUSH()`, `DMA_RD`, `DMA_WR`, `SMT_BUF`, frame status bits (`EN_IRQ_EOF`, `LOC_TX`, `LAST_FRAG`, `FIRST_FRAG`, `LAN_TX`, `RING_DOWN`, `OUT_OF_TXD`), descriptor accessors such as `HWM_GET_TX_PHYS()`, `HWM_GET_TX_LEN()`, `HWM_GET_RX_FRAG_LEN()`, `HWM_GET_RX_USED()`, `HWM_GET_RX_FREE()`, and `HWM_RX_CHECK()`.

## Control Flow
The header contributes inline control through macros. `HWM_RX_CHECK()` triggers `mac_drv_fill_rxd()` when receive descriptors fall below a low-water mark unless flow control is disabled. Descriptor macros decode little-endian hardware fields through `AIX_REVERSE()` and queue counters maintained by HWM code.

## Dependencies
It includes `mbuf.h` and relies on descriptor structures from `fplustm.h`, queue fields under `smc->hw.fp`, OS-specific DMA sync definitions from `osdef1st.h`, and helper functions such as `mac_drv_fill_rxd()`.

## Integration Points
OS-specific driver code uses this header to inspect descriptors, refill RX rings, track queued SMT/LLC frames, and synchronize DMA buffers. `fplustm.c` initializes the FORMAC queues that these macros inspect. SMT frame send/receive paths use `SMbuf` queues in `struct hw_modul`.

## Risks
Default DMA sync macros are no-ops unless overridden, so a platform port must define them correctly. `HWM_GET_RX_FREE()` subtracts one descriptor as an ASIC erratum workaround; callers must not treat it as the raw free count. The HWM state mixes ISR flags, queues, and current TX state, so inconsistent serialization can corrupt ring handling. The descriptor accessor macros assume the descriptor pointer type matches FORMAC tag-mode structures.

## Test/Build Signals
Build should catch OS-specific descriptor extension sizing and required macro overrides. Runtime validation should cover RX refill low-water behavior, descriptor length/address decoding, SMT mbuf pool allocation/free, local versus LAN transmit flags, direct-beacon/SMT/NSA pass modes, and out-of-RXD error accounting.
