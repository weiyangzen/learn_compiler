# Research: sources/linux/drivers/net/wireless/ath/ath10k/hw.c

## Purpose

This file provides concrete hardware descriptions and hardware-specific helper operations for ath10k devices. It defines register base tables, target hardware value tables, Copy Engine register maps, QCA6174 clock parameters, survey counter conversion, coverage-class register programming, QCA6174 PLL setup, segmented diagnostic firmware download, and per-chip hardware operation callbacks.

## Important APIs/Data Structures

- Exported hardware tables include `qca988x_regs`, `qca6174_regs`, `qca99x0_regs`, `qca4019_regs`, `wcn3990_regs`, `qca988x_values`, `qca6174_values`, `qca99x0_values`, `qca9888_values`, `qca4019_values`, `wcn3990_values`, `wcn3990_ce_regs`, and `qcax_ce_regs`.
- `qca6174_clk` maps reference clock selections to PLL divider, fraction, settle-time, reference divider, and output divider parameters.
- Public functions are `ath10k_hw_fill_survey_time` and `ath10k_hw_diag_fast_download`.
- Hardware callback tables are `qca988x_ops`, `qca99x0_ops`, `qca6174_ops`, `qca6174_sdio_ops`, and `wcn3990_ops`.
- Internal helpers include coverage-class programming, QCA6174 PLL enablement, target memory region mapping, diagnostic segment download, and HTT TX RSSI flag/padding decoders.

## Control Flow

- Static initialization provides register and capability tables selected elsewhere through `ar->regs`, `ar->hw_values`, and `ar->hw_params.hw_ops`.
- `ath10k_hw_fill_survey_time` compares current and previous cycle counters, applies wraparound policy from `ar->hw_params.cc_wraparound_type`, converts counters with `CCNT_TO_MSEC`, and fills survey time/busy fields.
- `ath10k_hw_qca988x_set_coverage_class` takes `conf_mutex`, defers if the core is not running, reads slot/ACK/CTS/PHY clock registers, validates expected units, recalculates timing by adding propagation delay per coverage class, writes hardware registers, and adjusts firmware dbglog configuration so firmware resets can be observed.
- `ath10k_hw_qca6174_enable_pll_clock` reads efuse reference clock selection, programs PLL config/settle/core clock registers via BMI, waits for sync completion twice, enables the CPU clock, and writes firmware-visible init/speed values.
- `ath10k_hw_diag_fast_download` validates the segmented BMI firmware header, walks metadata records, sets start address markers, rejects unsupported segment types, and writes valid segments either directly or through the MSB-remapping helper when they cross target memory windows.
- HTT TX RSSI helpers interpret completion flags differently for WCN3990 versus other chips and compute padding added by optional retries/timestamp fields.

## Dependencies

- Local ath10k headers: `core.h`, `hw.h`, `hif.h`, `wmi-ops.h`, `bmi.h`, and `rx_desc.h`.
- Register field manipulation depends on macros from `hw.h` plus Linux `bitops` and `bitfield` helpers.
- Coverage-class and diagnostic flows use `ath10k_hif_read32`, `ath10k_hif_write32`, `ath10k_hif_diag_write`, `ath10k_bmi_read_soc_reg`, `ath10k_bmi_write_soc_reg`, `ath10k_bmi_write_memory`, and `ath10k_bmi_set_start`.
- Firmware logging and coverage behavior integrate with WMI through `ath10k_wmi_dbglog_cfg` and debug helpers.

## Integration Points

- Chip probe and bus code consume these tables to populate `ar->regs`, `ar->hw_values`, and `ar->hw_params` before HTT, WMI, HIF, and BMI paths use register macros.
- Copy Engine code uses the CE register maps to program ring bases, watermarks, interrupts, halting, and misc error handling for WCN3990 and QCA-style targets.
- mac80211 survey reporting consumes `ath10k_hw_fill_survey_time` output through `struct survey_info`.
- Firmware boot can use `ath10k_hw_diag_fast_download` when the hardware parameters select diagnostic CE download or large segmented transfer support.
- HTT RX/TX completion code calls hardware ops through inline wrappers from `hw.h` to decode TX data RSSI fields.

## Risks

- Register tables are hardware contracts. A wrong base address, mask, or CE register offset can prevent boot, break interrupts, or corrupt DMA rings.
- Coverage-class programming bypasses firmware ownership of MAC registers; firmware resets or unexpected PHY clock values can invalidate cached register assumptions.
- PLL setup is explicitly sequence-sensitive. Reordering, relaxing waits, or accepting invalid efuse selections can leave QCA6174 targets unstable.
- Diagnostic download must preserve memory-window mapping and restore the DRAM mapping after MSB writes; failures here can strand later diagnostic accesses in the wrong region.
- Segmented firmware parsing is bounds-sensitive. Incorrect length accounting could read past the firmware buffer or skip required start/done records.
- RSSI flag interpretation is chip-specific; using the wrong callback misparses TX completion layouts.

## Test/Build Signals

- Build signal: this file must match all declarations in `hw.h`, including register/value/ops externs and helper prototypes.
- Boot signal: hardware bring-up should select valid register/value/ops tables, complete PLL setup where required, and reach firmware initialization without BMI/HIF register errors.
- Survey signal: channel survey time and busy time should remain monotonic across normal reads and known counter wraparound modes.
- Coverage signal: nonzero coverage class should update slot and ACK/CTS timeout registers and preserve the configured value across firmware restart notifications.
- Firmware-download signal: segmented diagnostic download should reject bad magic, unsupported flags, truncated metadata, and unsupported segment markers while successfully writing valid segments and setting the start address.
