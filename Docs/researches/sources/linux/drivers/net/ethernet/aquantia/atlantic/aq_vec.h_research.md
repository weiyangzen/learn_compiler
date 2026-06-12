# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_vec.h

## Purpose
`aq_vec.h` declares the vector API used to connect NIC lifecycle, rings, NAPI polling, and IRQ handlers while keeping `struct aq_vec_s` opaque outside `aq_vec.c`.

## Important APIs/Data Structures
- `aq_vec_isr()` and `aq_vec_isr_legacy()` are IRQ handlers for MSI-X/MSI and legacy INTx handling.
- `aq_vec_alloc()`, `aq_vec_ring_alloc()`, `aq_vec_init()`, `aq_vec_start()`, `aq_vec_stop()`, `aq_vec_deinit()`, `aq_vec_ring_free()`, and `aq_vec_free()` expose vector lifecycle stages.
- `aq_vec_get_affinity_mask()` provides CPU affinity hints for MSI-X IRQ allocation.
- `aq_vec_is_valid_tc()` and `aq_vec_get_sw_stats()` support statistics collection by traffic class.

## Control Flow
The header contains declarations only. The staged lifecycle allows netdev registration to allocate NAPI vectors before device open, then open-time code to allocate DMA rings and start hardware. Stop/deinit/free unwind those stages separately.

## Dependencies
It includes local NIC/ring/hardware headers and Linux IRQ, filter, and netdevice headers. It forward-declares the opaque vector and related hardware/ring stats types.

## Integration Points
`aq_nic.c` uses the vector API for registration, open, close, stats, and IRQ allocation. PCI IRQ code uses the ISR declarations. Ring code includes this header for ring parameter types and vector relationships.

## Risks
- The lifecycle is split across several functions; callers must pair allocation/init/start and stop/deinit/free in the correct order.
- Opaque `aq_vec_s` protects internals but makes all access dependent on accessor functions and correct private-data passing to IRQ handlers.

## Test/Build Signals
Build success confirms no circular include breakage among NIC, vector, and ring headers. Runtime validation comes from successful NAPI registration, IRQ scheduling, traffic-class stats reads, and clean free after partial ring allocation failures.
