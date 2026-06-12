# Research: sources/linux/drivers/net/wireless/ath/ath11k/hal.c

## Purpose

`hal.c` implements ath11k SRNG and copy-engine descriptor primitives. It builds the hardware ring configuration table, allocates shared read/write pointer memory, initializes source and destination rings, exposes ring producer/consumer helpers, configures shadow registers, programs WBM idle link lists, and dumps ring/interrupt diagnostics.

## Important APIs/Data Structures

- `hw_srng_config_template[]` defines per-ring-type start id, count, entry size, direction, LMAC status, and maximum size for REO, TCL, CE, WBM, RXDMA, and monitor rings.
- `ath11k_hal_srng_setup()` initializes one `struct hal_srng` from `struct hal_srng_params`, maps logical ring type/number/mac id to a hardware ring id, initializes software pointers, and programs hardware for non-LMAC rings.
- `ath11k_hal_srng_access_begin()` and `ath11k_hal_srng_access_end()` synchronize cached HP/TP state with hardware or firmware-shared pointer memory.
- `ath11k_hal_srng_src_get_next_entry()` and `ath11k_hal_srng_dst_get_next_entry()` are the core producer/consumer descriptor accessors.
- CE helpers include descriptor sizing and setters for CE source, destination, and destination-status descriptors.
- Shadow-register APIs include `ath11k_hal_srng_shadow_config()`, `ath11k_hal_srng_get_shadow_config()`, and `ath11k_hal_srng_shadow_update_hp_tp()`.
- Lifecycle APIs include `ath11k_hal_srng_init()`, `ath11k_hal_srng_deinit()`, `ath11k_hal_srng_clear()`, and `ath11k_hal_dump_srng_stats()`.

## Control Flow

Initialization starts with `ath11k_hal_srng_init()`, which zeros HAL state, creates a mutable SRNG config table from the template, allocates coherent RDP/WRP pointer arrays, and registers per-ring lockdep keys. `ath11k_hal_srng_create_config()` fills register bases and strides using hardware-specific macros from `ab`. Each ring setup then computes the ring id, initializes software state and pointer addresses, clears descriptor memory, applies endian flags, and calls source or destination hardware init unless the ring is LMAC-managed.

Runtime ring users lock `srng->lock`, call `access_begin()`, get or peek descriptors with source/destination helpers, fill or consume descriptors, then call `access_end()` to publish HP/TP updates. Source rings publish head pointers; destination rings publish tail pointers. LMAC rings use shared pointer memory, while non-LMAC rings write MMIO through `ath11k_hif_write32()`.

Teardown clears initialized flags, unregisters lock classes, frees coherent pointer arrays, and releases the dynamic config table. `ath11k_hal_srng_clear()` preserves allocated pointer buffers but resets firmware-visible pointer state across firmware restarts.

## Dependencies

This file includes Linux DMA/export support and ath11k HAL/TX descriptor, debug, and HIF headers. It depends heavily on register macros, HAL descriptor structs, field masks, DMA barriers, lockdep, jiffies, CE state, and external HIF read/write functions.

## Integration Points

TX, RX, CE, monitor, and firmware setup code all use this file for ring memory layout and descriptor movement. `dp_tx.c` relies on source ring helpers for TCL and REO command submission; `dp_rx.c` relies on destination/source helpers for RX, WBM, REO, RXDMA, and monitor rings. Firmware ring setup messages use HAL-provided entry sizes, base addresses, HP/TP addresses, flags, MSI info, and shadow-register configuration.

## Risks

Ring pointer arithmetic is central and fragile. Off-by-one, entry-size unit mistakes, missing barriers, or incorrect LMAC/non-LMAC pointer selection can wedge datapath rings. Shadow-register setup can overrun `HAL_SHADOW_NUM_REGS` if ring counts change without review. Hardware-specific register macro changes must preserve all ring-type register starts and strides. CE descriptor setters and WBM idle-list programming directly encode DMA addresses and field masks, so endian and address-width regressions are high impact.

## Test/Build Signals

Build coverage validates descriptor sizes, register macros, and exported symbols. Runtime signals include successful ring setup, HTT SRNG setup using returned params, active TX/RX traffic, no stalled interrupt groups, and useful `ath11k_hal_dump_srng_stats()` output when rings stop. Stress signals include monitor mode, firmware restart recovery through `ath11k_hal_srng_clear()`, and DMA/debug tools showing no invalid coherent-memory access.
