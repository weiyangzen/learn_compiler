# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_masks.h

## Purpose
Defines bitfield encodings for the TPC configuration register block. The header is the schema layer that turns raw words from the TPC0 CFG address map into named fields for rate limiting, clock gating, TSB range programming, lock state, LUT bases, counters, and debug status.

## Important APIs/Data Structures
The main API is the `*_SHIFT` and `*_MASK` macro pairs. Representative families include `DCORE0_TPC0_CFG_CLK_EN_*`, `DCORE0_TPC0_CFG_IQ_RL_*`, `DCORE0_TPC0_CFG_TSB_CFG_MTRR_*`, `DCORE0_TPC0_CFG_CGU_*`, `DCORE0_TPC0_CFG_LUT_FUNC*`, and counter fields such as `DCORE0_TPC0_CFG_TSB_INFLIGHT_CNTR_V_*`. The file exports 330 field macros total; representative entries are `DCORE0_TPC0_CFG_TPC_COUNT_V_SHIFT`, `DCORE0_TPC0_CFG_TPC_COUNT_V_MASK`, `DCORE0_TPC0_CFG_TPC_ID_V_SHIFT`, `DCORE0_TPC0_CFG_TPC_ID_V_MASK`, `DCORE0_TPC0_CFG_STALL_ON_ERR_V_SHIFT`, `DCORE0_TPC0_CFG_STALL_ON_ERR_V_MASK`.

## Control Flow
Callers pair these definitions with `dcore0_tpc0_cfg_regs.h`: select a register address, then compose or decode fields with the published shift/mask constants. The dominant flow is read-modify-write for control registers and direct masking for counters or sticky status.

## Dependencies
Depends only on the preprocessor plus consumers that also include the matching address header. The file contains 165 shift macros and 165 mask macros, so its value comes from keeping field placement synchronized with the raw MMIO map.

## Integration Points
Integrates with low-level Habanalabs register access code that programs or inspects the TPC0 configuration block. Any code that writes packed control words from `dcore0_tpc0_cfg_regs.h` should consume this header instead of hard-coded bit positions.

## Risks
The main risk is drift between this field map and the raw register-address map. If either side is regenerated independently, software can write the right register but the wrong bits. Packed control words also make it easy to forget masking or to assume counters are wider than the published masks.

## Test/Build Signals
Build-time signal is limited because the file contains only macros. Real validation comes from runtime MMIO behavior, plus any focused unit or smoke tests that verify representative fields land where the hardware expects them.
