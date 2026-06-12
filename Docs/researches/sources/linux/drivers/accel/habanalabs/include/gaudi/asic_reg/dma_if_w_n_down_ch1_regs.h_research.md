# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_w_n_down_ch1_regs.h

## Purpose
This header describes the MMIO register map for the west-north downstream channel 1 router-control block. It is functionally the channel-1 instance of the same `RTR_CTRL` template used by channel 0, exposing register offsets for permission selection, scrambling, rate limiting, end-to-end counters, remapping tables, and address-range filters.

## Important APIs/data structures
- Macro namespace: `mmDMA_IF_W_N_DOWN_CH1_*`.
- Base address region: `0x4C2108` through `0x4C2CBC`, which is offset from channel 0 but structurally identical.
- Major register families:
  `PERM_SEL`,
  `HBM_POLY_H3_[0..27]`,
  `SRAM_POLY_H3_[0..14]`,
  `SCRAM_{SRAM,HBM}_EN`,
  `RL_{HBM,PCI,SRAM}_*`,
  `E2E_{HBM,PCI}_{EN,WR_SIZE,RD_SIZE}`,
  `E2E_AW_*`,
  `E2E_AR_*`,
  `NON_LIN_EN`,
  `NL_HBM_SEL_[0..1]`,
  `NL_SRAM_BANK_[0..4]`,
  `NL_SRAM_OFFSET_[0..9]`,
  `NL_HBM_OFFSET_[0..18]`,
  `NL_HBM_PC_SEL_[0..3]`,
  `RANGE_SEC_*`,
  `RANGE_PRIV_*`,
  `RGL_*`.
- Diagnostic and stateful tables include per-HBM/per-subchannel E2E counters such as `E2E_AR_HBM2_CH1_CTR_CNT` and `E2E_AW_HBM1_CH0_CTR_WRAP`.

## Control flow
There is no logic inside the file, but the register families imply staged usage:
1. Initialize permission-selection and basic routing policy.
2. Load scrambling tables if obfuscation or integrity-related address/data transformations are enabled.
3. Configure per-target rate limiting for HBM, PCI, and SRAM traffic.
4. Seed E2E counter-control registers for write-address and read-address monitoring.
5. Program optional non-linear SRAM/HBM mapping tables.
6. Populate secure and privileged range tables for both address directions.
7. Read back hit/counter registers while validating traffic behavior on this channel.

The effective control flow in software is therefore configuration-table loading followed by monitoring.

## Dependencies
- No direct includes or type declarations.
- Requires surrounding driver code to provide MMIO read/write helpers and the policy data used to populate the tables.
- Shares its generated schema with channel 0 and south-side headers, implying that common driver routines can treat the block as a parameterized instance.

## Integration points
- Consumed when configuring the channel 1 path of the west-north DMA downstream router.
- Closely integrated with `dma_if_w_n_down_ch0_regs.h`; many call sites can probably reuse loops and data layouts, varying only channel selection.
- Sits below the broader `DMA_IF_W_N` block described in `dma_if_w_n_regs.h`.
- The `RANGE_SEC_*` and `RANGE_PRIV_*` groups connect this per-channel router to platform memory-access policy and fault-debug infrastructure.

## Risks
- The strongest risk is confusing channel instances: channel 0 and channel 1 expose the same family names with different prefixes and base offsets.
- Because the header contains both configuration registers and live counters, misuse can either misconfigure hardware or corrupt measurements used for debugging.
- Multiple overlapping policy mechanisms exist at once: permission select, range filters, rate limits, and non-linear remap tables. Debugging a failure requires knowing which layer actually caused it.
- Lack of bitfield definitions in the file means driver authors must not infer more than the macro names reliably provide.

## Test/build signals
- Build signal: macro-only, low compile risk.
- Symmetry signal: one-for-one alignment with `dma_if_w_n_down_ch0_regs.h` indicates an instance-generated block rather than bespoke logic.
- Runtime signal: channel-local E2E counters, wrap registers, and range-hit registers are the key observability hooks suggested by the file.
- Address signal: all offsets are consistently shifted relative to north channel 0, which helps detect accidental cross-channel register targeting.
