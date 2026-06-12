# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/hal.c

## Purpose

`hal.c` provides the common Wi-Fi 7 ath12k HAL implementation shared by the chip-specific HAL operation tables. It selects the correct register table, descriptor size, return-buffer-manager mapping, and HAL parameters for each supported hardware revision, then implements reusable SRNG, CE, REO queue LUT, WBM idle-list, and cookie-conversion helpers.

## Important APIs/Data Structures

- `ath12k_wifi7_hw_ver_map[]` maps `ab->hw_rev` to `hal_ops`, `hal_desc_sz`, `tcl_to_wbm_rbm_map`, `hal_params`, and `hw_regs`.
- `ath12k_wifi7_hal_init()` clears `ab->hal` and installs the mapped operations, register offsets, HAL parameters, and WBM TX release descriptor size.
- SRNG setup APIs: `ath12k_wifi7_hal_srng_dst_hw_init()`, `ath12k_wifi7_hal_srng_src_hw_init()`, `ath12k_wifi7_hal_set_umac_srng_ptr_addr()`, `ath12k_wifi7_hal_srng_get_ring_id()`, and `ath12k_wifi7_hal_srng_update_shadow_config()`.
- CE descriptor APIs: `ath12k_wifi7_hal_ce_get_desc_size()`, `ath12k_wifi7_hal_ce_src_set_desc()`, `ath12k_wifi7_hal_ce_dst_set_desc()`, `ath12k_wifi7_hal_ce_dst_setup()`, and `ath12k_wifi7_hal_ce_dst_status_get_length()`.
- WBM/REO helpers: `ath12k_wifi7_hal_set_link_desc_addr()`, `ath12k_wifi7_hal_setup_link_idle_list()`, `ath12k_wifi7_hal_reoq_lut_addr_read_enable()`, `ath12k_wifi7_hal_reoq_lut_set_max_peerid()`, `ath12k_wifi7_hal_write_reoq_lut_addr()`, `ath12k_wifi7_hal_write_ml_reoq_lut_addr()`, `ath12k_wifi7_hal_cc_config()`, and `ath12k_wifi7_hal_get_idle_link_rbm()`.

## Control Flow

Initialization starts in `ath12k_wifi7_hal_init()`, which indexes `ath12k_wifi7_hw_ver_map` with `ab->hw_rev` and populates the live `struct ath12k_hal`. Chip-specific `hal_ops` later call back into this file for generic source and destination SRNG hardware setup. Destination SRNG setup optionally programs MSI fields, writes ring base and size, writes ring ID and interrupt thresholds, programs the host head-pointer address through the RDP allocation, clears hardware HP/TP registers, updates the host cached HP, then enables the ring misc register. Source SRNG setup mirrors this for consumer interrupt fields and tail-pointer address handling, with a special path that skips TP programming for the WBM idle link ring.

Shadow-register setup assigns a bounded shadow register slot, computes the target HP or TP register from the ring type and ring number, records it in `hal->shadow_reg_addr`, and updates the ring's cached HP/TP pointer to point at `HAL_SHADOW_REG(index)`. CE and WBM helper flows are mostly descriptor encoders that write little-endian physical address, cookie, RBM, length, and status fields. REO queue LUT and cookie-conversion setup perform direct `ath12k_hif_read32()`/`ath12k_hif_write32()` register programming under the register map selected during initialization.

## Dependencies

This file includes chip headers for QCN9274, WCN7850, and QCC2072 to populate the version map. It depends on common ath12k core, HIF MMIO accessors, debug/warn helpers, `hal_desc.h` descriptor layouts, `hal_tx.h` TX register helpers, and the generic `struct ath12k_hal`, `struct hal_srng`, `struct hal_srng_config`, and `struct ath12k_base` definitions from neighboring HAL headers.

## Integration Points

`hal_qcn9274_ops` and `hal_qcc2072_ops` both install many functions from this file into their `struct hal_ops`. The data path and copy-engine code use the CE descriptor helpers and SRNG setup callbacks indirectly through `ab->hal.ops`. REO setup code uses the LUT and cookie-conversion helpers through HAL operations. Hardware-version selection links this common implementation to chip-specific register tables such as `qcn9274_v1_regs`, `qcn9274_v2_regs`, `ipq5332_regs`, `ipq5424_regs`, `qcc2072_regs`, and WCN7850 data.

## Risks

- `ath12k_wifi7_hal_init()` assumes `ab->hw_rev` is a valid index into `ath12k_wifi7_hw_ver_map`; an unmapped revision would leave NULL operation or register pointers.
- Register offsets are computed from chip tables, so one wrong base offset affects SRNG programming, interrupt delivery, and host pointer synchronization.
- Shadow-register allocation only checks the maximum count; callers must avoid configuring unsupported rings or duplicate mappings that would make HP/TP tracking ambiguous.
- `ath12k_wifi7_hal_setup_link_idle_list()` performs low-level scatter-list pointer programming and assumes `nsbufs` and `sbuf[0]` are valid.
- QCC2072 maps REO LUT base fields as undefined in its register table, so callers must avoid LUT helpers when the selected register table does not define the relevant registers.

## Test/Build Signals

Build coverage should compile this file with all referenced chip HAL objects enabled so `ath12k_wifi7_hw_ver_map` resolves its externs. Runtime smoke signals are successful HAL init for each supported `hw_rev`, SRNG create/start without invalid ring warnings, CE transfers completing with expected destination lengths, WBM idle link list setup without invalid RBM errors, and REO queue/cookie-conversion register programming not producing firmware or MMIO faults.
