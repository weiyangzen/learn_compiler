# Research: sources/linux/drivers/net/wireless/ath/ath12k/hal.c

## Purpose
`hal.c` implements common Hardware Abstraction Layer glue for ath12k SRNG rings, CE descriptor wrappers, REO and RX buffer descriptor wrappers, shadow register configuration, shared ring pointer memory, ring diagnostics, and TLV header encode/decode helpers.

## Important APIs/data structures
The main object is `struct ath12k_hal`, especially `srng_list`, hardware-specific `hal_ops`, `rdp` and `wrp` shared pointer memory, and `srng_config`. Public APIs include SRNG setup/access helpers, source/destination descriptor accessors, free-entry counters, HP/TP address queries, shadow config helpers, CE descriptor wrappers, REO setup wrappers, RX buffer address get/set wrappers, `ath12k_hal_srng_init()`, `ath12k_hal_srng_deinit()`, and TLV encode/decode functions.

## Control flow
Initialization asks hardware ops to create the SRNG config table, stores the device pointer, allocates coherent read/write pointer arrays, and registers per-ring lockdep keys. `ath12k_hal_srng_setup()` resolves a ring ID, fills `hal_srng`, clears ring memory, initializes source or destination pointer state, chooses UMAC MMIO pointers or LMAC shared-memory pointers, optionally initializes hardware registers, and configures CE destination rings. Access begin caches hardware head/tail pointers; access end publishes software pointer updates with DMA barriers and either shared memory writes or HIF MMIO writes.

## Dependencies
The file includes `debug.h` and `hif.h`, uses Linux DMA coherent allocation, spinlocks, lockdep, jiffies, memory barriers, and hardware-specific `hal_ops` callbacks declared in `hal.h`.

## Integration points
RX, TX, monitor, CE, HTC, and HTT setup all use SRNG APIs here. HIF provides MMIO writes for UMAC rings. Hardware-specific files provide ring ID mapping, register programming, descriptor field packing, and descriptor extraction through `hal_ops`.

## Risks
SRNG pointer arithmetic and memory barriers are critical; incorrect begin/end pairing can corrupt rings or lose descriptors. LMAC rings depend on coherent `rdp`/`wrp` indexing derived from ring IDs. Diagnostic dump dereferences initialized ring pointers and assumes active CE/IRQ state.

## Test/build signals
Signals include successful SRNG init/deinit without leaks, valid ring IDs for every configured ring type, no lockdep warnings on ring locks, functioning CE/RX/TX rings, and useful SRNG pointer dumps when interrupts stall.
