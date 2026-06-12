# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_llh.c

## Purpose

`hw_atl_llh.c` is the implementation half of the Atlantic low-level hardware helper layer. It turns named hardware operations into direct MMIO register reads, writes, and bitfield updates against the register addresses and masks defined in `hw_atl_llh_internal.h`. The file is largely mechanical: each function exposes one register field or small register group to higher layers without embedding policy about NIC setup, firmware protocol, or network stack behavior.

The covered register domains include temperature sensing, SMBus, global reset/semaphore state, statistics counters, interrupts, RX/TX DMA descriptors, RX packet buffer and filters, RSS, VLAN and L3/L4 filtering, checksum/LRO/LSO offloads, traffic schedulers, reset-disable controls, MAC/PCS/MDIO access, scratchpad registers, and firmware semaphores.

## Important APIs/Data Structures

The file exports functions declared in `hw_atl_llh.h`. There are no local structs; the central handle is `struct aq_hw_s *aq_hw`, passed through to MMIO helper routines from `../aq_hw_utils.h`.

Important API families:

- Temperature and SMBus: `hw_atl_ts_*`, `hw_atl_smb0_*`.
- Global state and semaphores: `hw_atl_reg_glb_cpu_sem_set/get`, `hw_atl_glb_soft_res_set/get`, `hw_atl_reg_glb_mif_id_get`.
- Statistics: `hw_atl_stats_*_counter_get`, `hw_atl_rpb_rx_dma_drop_pkt_cnt_get`, and MSM counter readers.
- Interrupts: `hw_atl_itr_*`, `hw_atl_reg_gen_irq_map_set`, `hw_atl_reg_irq_*`.
- RX DMA/RPF/RPB/RPO: `hw_atl_rdm_*`, `hw_atl_reg_rx_*`, `hw_atl_rpb_*`, `hw_atl_rpf*`, `hw_atl_rpo_*`.
- TX DMA/TPB/TPO/TPS/THM: `hw_atl_tdm_*`, `hw_atl_tpb_*`, `hw_atl_tpo_*`, `hw_atl_tps_*`, `hw_atl_thm_*`.
- MDIO/PCS/MSM/scratchpad: `hw_atl_msm_*`, `hw_atl_pcs_ptp_clock_*`, `hw_atl_glb_mdio_iface*`, `hw_atl_mdio_busy_get`, `hw_atl_scrpad*`, and `hw_atl_sem_*`.

The common implementation primitives are `aq_hw_write_reg`, `aq_hw_read_reg`, `aq_hw_write_reg_bit`, `aq_hw_read_reg_bit`, and `aq_hw_read_reg64`.

## Control Flow

Most functions are single-step wrappers:

1. Select a register address macro and, when needed, a mask and shift macro.
2. Call the matching `aq_hw_*` MMIO helper.
3. Return the raw register or extracted bitfield value for getters.

Indexed resources use either address macros with stride arithmetic, such as descriptor and filter address macros, or local static lookup tables. Interrupt mapping helpers are the clearest example of the table pattern: RX/TX queue indices select per-queue register addresses, masks, and shifts before writing an interrupt vector or enable bit.

Some helpers perform multi-register writes for compound values. For example, L2 unicast destination address setters split a MAC address into LSW/MSW registers, and IPv6 L3/L4 filter setters write multiple consecutive address registers. The LRO maximum-descriptor helper maps abstract values to hardware field encodings before writing.

## Dependencies

Direct dependencies in the file are:

- `hw_atl_llh.h` for public prototypes.
- `hw_atl_llh_internal.h` for register address, mask, shift, width, default, and indexed-address macros.
- `../aq_hw_utils.h` for MMIO access helpers and bit operations.

The functions depend on the caller providing valid `struct aq_hw_s` state and valid indices for queue, descriptor, filter, throttle, DCA, traffic class, and similar indexed hardware resources. Bounds are documented mostly in the internal register macros, not enforced in this implementation.

## Integration Points

This file is the register-access substrate used by Atlantic hardware setup and firmware utility code. Higher-level files can call named LLH helpers instead of repeating register constants. `hw_atl_utils.c` uses this layer for reset-disable handling, semaphore access, firmware scratchpad access, MAC/firmware feature probing, DMA drop statistics, and hardware counter reads.

The public header makes the functions available to chip-specific A0/B0 paths and other Atlantic driver modules that configure queue rings, interrupts, filters, RSS, checksum offload, loopback, LRO/LSO, VLAN handling, and MDIO/PCS operations.

## Risks

- Indexed helpers do not validate bounds, so an invalid descriptor, queue, DCA, filter, or traffic-class index can select unintended registers or overrun local lookup tables.
- Many helpers are generated-style read/modify/write operations. Incorrect masks or shifts in `hw_atl_llh_internal.h` will silently corrupt adjacent fields.
- MMIO access ordering is delegated to `aq_hw_utils.h`; this file does not add barriers, retries, or error checks.
- Register semantics such as write-one-to-clear, latch behavior, or side effects are hidden behind generic write helpers. Callers must know when a raw set/get is safe.
- Several areas share registers with multiple bitfields, making concurrent or unsynchronized read/modify/write sequences risky if another path can modify the same register.

## Test/Build Signals

Build coverage should catch prototype mismatches with `hw_atl_llh.h`, missing macros from `hw_atl_llh_internal.h`, and type errors around `u32`/`u64` MMIO access. Runtime validation is hardware-dependent: useful signals include successful driver probe, reset, queue setup, interrupt mapping, RSS/filter programming, link traffic, stats updates, and MDIO/firmware interactions on supported Atlantic revisions.

Focused regression checks should exercise representative indexed helpers at valid boundary indices, because the implementation relies on caller-side range discipline. Static analysis can also flag unchecked array indexing in interrupt helper tables and register-address arithmetic fed from external configuration.
