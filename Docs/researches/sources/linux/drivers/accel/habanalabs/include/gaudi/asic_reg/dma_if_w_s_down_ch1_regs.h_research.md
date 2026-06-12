# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_w_s_down_ch1_regs.h

## Purpose
This file is the generated register map for the west-south downstream channel 1 router-control instance. It lets the driver address the channel-1 south router registers symbolically when setting permissions, traffic shaping, E2E observability, remapping, and secure/privileged range filters.

## Important APIs/data structures
- Macro namespace: `mmDMA_IF_W_S_DOWN_CH1_*`.
- Address region: `0x482108`-`0x482CBC`.
- Primary register families exposed by the file:
  `PERM_SEL`,
  `HBM_POLY_H3_[0..27]`,
  `SRAM_POLY_H3_[0..14]`,
  `SCRAM_{SRAM,HBM}_EN`,
  `RL_{HBM,PCI,SRAM}_*`,
  `E2E_{HBM,PCI}_{EN,WR_SIZE,RD_SIZE}`,
  `E2E_AW_*`, `E2E_AR_*`,
  `NON_LIN_EN`,
  `NL_HBM_SEL_[0..1]`,
  `NL_SRAM_BANK_[0..4]`,
  `NL_SRAM_OFFSET_[0..9]`,
  `NL_HBM_OFFSET_[0..18]`,
  `NL_HBM_PC_SEL_[0..3]`,
  `RANGE_SEC_*`,
  `RANGE_PRIV_*`,
  `RGL_*`.
- Rich diagnostic/data-table content includes 16-entry address window tables and per-HBM/per-subchannel E2E counter groups for both address directions.

## Control flow
The file contains no runtime logic, but it encodes a hardware-configuration workflow:
1. Choose permission behavior via `PERM_SEL`.
2. Program optional scrambling coefficients and enable bits.
3. Establish rate limits and timeouts for HBM, PCI, and SRAM traffic.
4. Configure E2E sizes and counters for write-address and read-address monitoring.
5. Load non-linear bank and offset tables if address remapping is needed.
6. Define secure and privileged address windows for both `AW` and `AR`.
7. Read `HIT` and counter registers to confirm routing/policy behavior.

In practice, consuming code will likely apply the same control routine as channel 0 with a different base symbol set.

## Dependencies
- No direct source dependencies beyond the C preprocessor.
- Semantically depends on MMIO accessor code and on external knowledge of register bitfields and reset semantics.
- Generated from the same `RTR_CTRL` template as the other downstream channel headers in this work item.

## Integration points
- Companion to `dma_if_w_s_down_ch0_regs.h` for the second south downstream channel.
- Sits beneath the higher-level `DMA_IF_W_S` interface configured via `dma_if_w_s_regs.h`.
- Can likely participate in shared per-channel setup code across all four `*_down_ch[01]_regs.h` files because the feature set is structurally identical.

## Risks
- The biggest maintenance risk is instance confusion across both dimension axes: north vs. south and channel 0 vs. channel 1.
- Similar register families for `AW` and `AR` can hide direction-specific bugs if software reuses the wrong table for reads or writes.
- Security and privilege windows are represented as separate but similarly structured tables; programming one without the other may leave policy gaps.
- The header gives no indication of required synchronization or quiesce points before reprogramming live routing state.

## Test/build signals
- Build signal: macro-only generated header, so compilation success says little beyond syntactic validity.
- Structural signal: exact family parity with the other three downstream headers is strong evidence of a templated hardware block.
- Runtime signal: validation should focus on per-channel traffic behavior, E2E counter movement, and `RANGE_SEC_HIT_*` / `RANGE_PRIV_HIT_*` observability rather than compile-time checks.
