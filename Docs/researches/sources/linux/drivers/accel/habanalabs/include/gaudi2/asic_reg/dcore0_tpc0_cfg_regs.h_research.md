# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_regs.h

## Purpose
Defines the main TPC0 configuration register block for Gaudi2. The inventory spans identity and enable state, queue/rate-limit controls, translation or memory-range programming (`TSB_CFG_MTRR_*`), lock arrays, compute-gating controls, LUT bases, interrupt/debug state, and inflight counters.

## Important APIs/Data Structures
The API is the `mmDCORE0_TPC0_CFG_*` bank. Important clusters include the scalar controls (`TPC_COUNT`, `TPC_ID`, `STALL_ON_ERR`, `CLK_EN`), the repeated `TSB_CFG_MTRR_*` and `TPC_LOCK_*` arrays, `CGU_*` controls, `LUT_FUNC*` base-address pairs, and terminal counter/status registers such as `TSB_INFLIGHT_CNTR` and `IRQ_OCCOUPY_CNTR`. The header exports 103 address macros over the range `0x400BC18`-`0x400BDFC`; representative entries are `mmDCORE0_TPC0_CFG_TPC_COUNT`, `mmDCORE0_TPC0_CFG_TPC_ID`, `mmDCORE0_TPC0_CFG_STALL_ON_ERR`, `mmDCORE0_TPC0_CFG_CLK_EN`, `mmDCORE0_TPC0_CFG_IQ_RL_EN`, `mmDCORE0_TPC0_CFG_IQ_RL_SAT`.

## Control Flow
The inferred programming flow starts with identity and enable state, then optional range and lock configuration, followed by feature gating and LUT setup before status and counters are sampled during runtime or debug.

## Dependencies
Depends on MMIO helpers and on `dcore0_tpc0_cfg_masks.h` for field encoding and decoding. It also anchors the more specialized kernel, tensor, and QM configuration sub-banks nearby.

## Integration Points
Integrates as the root configuration surface for TPC0 execution. Higher-level Habanalabs bring-up, dispatch, debug, and error-handling paths likely touch this bank directly.

## Risks
This block exposes many unrelated knobs in one flat namespace, so wrong-address writes are a serious maintenance risk. Repeated arrays and packed fields make index mismatches and misdecoded counters especially likely.

## Test/Build Signals
Compile-time signal is weak. Runtime confidence comes from successful setup, sane counter movement, and correct fault behavior after representative control and status registers are exercised.
