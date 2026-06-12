# Research: sources/linux/drivers/net/ethernet/natsemi/sonic.h

## Purpose
`sonic.h` defines the register map, bit masks, descriptor layouts, ring sizes, private state, prototypes, and descriptor access helpers for the shared SONIC Ethernet core. It is the contract between machine-specific SONIC drivers and `sonic.c`.

## Important APIs/Data Structures
The file defines SONIC register offsets (`SONIC_CMD`, `SONIC_DCR`, `SONIC_ISR`, descriptor address registers, CAM registers, tally counters), command/control/interrupt bit masks, descriptor element offsets for receive resources, receive descriptors, transmit descriptors, and CAM descriptors, and constants for 16-bit versus 32-bit bus mode. `struct sonic_local` stores DMA mode, register offset, descriptor pointers and logical addresses, RX/TX SKB arrays, DMA mapping addresses, ring cursors, debug mask, owning device, stats, and spinlock.

Inline helpers `sonic_buf_put()` and `sonic_buf_get()` abstract the bus-width and endian-sensitive layout of SONIC DMA descriptor memory. Higher-level helpers such as `sonic_cda_put()`, `sonic_tda_get()`, `sonic_rda_put()`, `sonic_rra_get()`, `sonic_rr_addr()`, and `sonic_rr_entry()` are the intended descriptor access APIs for `sonic.c`.

## Control Flow
This header has no standalone runtime control flow, but it shapes the control flow of the shared core. Machine drivers set `dma_bitmode`, `reg_offset`, `device`, and `base_addr`; then `sonic_alloc_descriptors()` uses the constants here to carve the coherent descriptor block into CAM, TX, RX descriptor, and RX resource areas. Runtime TX/RX paths use the inline accessors to read and write descriptor slots according to the selected bus mode.

## Dependencies
The header depends on kernel networking and DMA types included by the including C file. Endianness-sensitive descriptor helpers use `__BIG_ENDIAN`, `__raw_readw()`, and `__raw_writew()`. The prototypes assume standard kernel types such as `struct net_device`, `struct sk_buff`, `irqreturn_t`, `struct net_device_stats`, and `bool` are already visible.

## Integration Points
The main integration point is textual inclusion by platform drivers before `sonic.c`. Its prototypes allow machine-specific `net_device_ops` to point at shared functions, while its descriptor helpers hide architecture/bus layout differences from the core. The `version` string is also defined here and printed through `sonic_msg_init()`.

## Risks
The comments explicitly warn that descriptor layout is bus-size and endian dependent. Incorrect `dma_bitmode` will make all descriptor accesses land at the wrong halfwords. Ring sizes are powers of two and masks assume that property. `SIZEOF_SONIC_DESC` is measured in bus-size units, so coherent allocation/free size must always multiply by `SONIC_BUS_SCALE()`.

## Test/Build Signals
Build signals are successful compilation of each including SONIC platform driver on its target architecture. Runtime validation is indirect: coherent descriptor allocation sizes match, RX/TX ring indices wrap correctly, CAM programming accepts unicast/multicast filters, and no warnings appear from descriptor/resource lookup failures in `sonic.c`.
