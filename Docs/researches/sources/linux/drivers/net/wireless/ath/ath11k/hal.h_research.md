# Research: sources/linux/drivers/net/wireless/ath/ath11k/hal.h

## Purpose
`hal.h` is the central ath11k hardware abstraction layer header for SRNG rings, REO commands, WBM link descriptor setup, CE descriptor helpers, and register layout constants. It gives the data path and transport layers a common vocabulary for ring ids, ring types, register offsets, descriptor sizes, interrupt thresholds, buffer managers, REO command/status payloads, and the `struct ath11k_hal` state stored under `struct ath11k_base`.

## Important APIs/Data Structures
Important constants include ring geometry such as `HAL_LINK_DESC_SIZE`, `HAL_LINK_DESC_ALIGN`, `HAL_NUM_*_PER_LINK_DESC`, SRNG register group counts, default interrupt thresholds, DSCP/TID table sizes, and WBM scatter limits. Register macros are split by block: TCL, REO, CE, WBM, RXDMA, shadow registers, and hardware-specific CE base definitions.

`enum hal_srng_ring_id` enumerates hardware ring ids across UMAC, CE, WBM, and LMAC ranges. `enum hal_ring_type` maps driver-facing ring roles such as `HAL_TCL_DATA`, `HAL_REO_CMD`, `HAL_WBM2SW_RELEASE`, and RXDMA monitor rings. `struct hal_srng_params` carries setup-time ring memory, interrupt, MSI, and threshold configuration. `struct hal_srng` is the live ring object, with shared fields plus source-ring and destination-ring unions for head/tail pointer state.

REO command and status structures include `struct ath11k_hal_reo_cmd`, `struct hal_reo_status`, and specific status payloads for queue stats, flush queue/cache, unblock cache, timeout list, and descriptor threshold events. `struct ath11k_hal` owns the full SRNG table, register shadow memory, write/read pointer memory, REO blocking resource bookkeeping, and per-ring lock class keys.

The declared APIs cover REO queue descriptor sizing/setup, REO command-ring initialization, WBM idle-list setup, SRNG setup/access helpers, CE descriptor helpers, shadow-register configuration, and ring stats dumping.

## Control Flow
This header does not implement runtime control flow, but it defines the control contracts used by HAL implementation files. A typical ring flow is: allocate/configure `hal_srng_params`, call `ath11k_hal_srng_setup()`, bracket producer or consumer access with `ath11k_hal_srng_access_begin()` and `ath11k_hal_srng_access_end()`, then use source or destination next-entry helpers based on `hal_srng.ring_dir`.

REO command flow is represented by `ath11k_hal_reo_cmd`: callers populate address, flags, update masks, queue number, PN data, and BA window information, then pass it to the command-send implementation. Status flow is represented by `struct hal_reo_status`, where a common header is paired with a union selected by the command/status type.

## Dependencies
`hal.h` includes `hal_desc.h` and `rx_desc.h`, and forward declares `struct ath11k_base`. It relies on kernel bit macros such as `BIT`, `GENMASK`, and `dma_addr_t`, and on descriptor enums/types from `hal_desc.h`, including WBM release modules, release reasons, link descriptors, and REO queue descriptors.

## Integration Points
The file is consumed by RX/TX HAL code, DP code, CE transport code, and hardware-specific HIF implementations. Register macros that dereference `ab->hw_params.regs` bind generic HAL code to SoC-specific register tables. `ath11k_hal_srng_get_hp_addr()` and `ath11k_hal_srng_get_tp_addr()` integrate SRNG rings with hardware/FW-visible pointer memory. The `ath11k_hal` member embedded in `struct ath11k_base` is the shared state used by command submission, SRNG setup, shadow-register programming, and REO blocking-resource tracking.

## Risks
The register and bitfield macros are tightly coupled to hardware definitions; an incorrect offset or mask can silently corrupt ring setup. The `hal_srng` source/destination union requires callers to respect ring direction. Shadow-register and hardware-register macros depend on `ab->hw_params.regs` being initialized for the current target. REO blocking-resource state has a small fixed bitmap and must stay synchronized with flush/unblock status parsing. Several fields represent DMA addresses and hardware pointer memory, so address-width and alignment errors are high impact.

## Test/Build Signals
Compile signals come from all ath11k HAL/DP/CE users including this header and from structure/macro names matching descriptor definitions. Runtime signals include successful SRNG initialization, no invalid ring id warnings, functional TX/RX completions, REO command status responses, and stable interrupt behavior. Useful focused checks are ath11k module builds across supported SoCs and smoke tests that exercise WMI startup, data TX/RX, monitor RX, and suspend/resume paths using SRNG and shadow-register updates.
