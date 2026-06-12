# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_w_s_down_ch0_regs.h

## Purpose
This header provides the generated MMIO register definitions for the west-south downstream channel 0 router-control block (`DMA_IF_W_S_DOWN_CH0`). It is the south-side analogue of the north channel-0 router block and exists so the driver can program per-channel downstream routing behavior on the south west DMA path.

## Important APIs/data structures
- Macro namespace: `mmDMA_IF_W_S_DOWN_CH0_*`.
- Address range: `0x481108`-`0x481CBC`.
- Functional register families:
  `PERM_SEL`,
  `HBM_POLY_H3_[0..27]`,
  `SRAM_POLY_H3_[0..14]`,
  `SCRAM_{SRAM,HBM}_EN`,
  `RL_HBM_*`, `RL_PCI_*`, `RL_SRAM_*`,
  `E2E_HBM_EN`, `E2E_PCI_EN`, `E2E_*_{WR_SIZE,RD_SIZE}`,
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
- The `RANGE_*` tables are split by direction (`AW` for writes, `AR` for reads) and by policy class (`SEC` and `PRIV`), each with 16 base/mask slots and hit-reporting registers.

## Control flow
There is no code flow in the header, but its organization suggests the intended configuration flow:
1. Select permission mode and optional scrambling setup.
2. Enable or tune HBM/PCI/SRAM rate limiters.
3. Configure E2E monitors for read and write traffic classes.
4. Program non-linear remapping tables if the south channel uses bank/offset indirection.
5. Define secure and privileged address windows for both `AW` and `AR`.
6. Observe hit/counter registers to verify behavior or triage protection faults.

The file groups these stages sequentially, which makes it easier for driver code reviews to align register writes with hardware feature areas.

## Dependencies
- Standalone generated header; no includes.
- Consumed by MMIO-capable driver code elsewhere in the Gaudi stack.
- Derived from the same register-generation source schema as the north/south channel siblings.

## Integration points
- Works with `dma_if_w_s_regs.h`, which configures the higher-level south DMA interface above this downstream channel block.
- Mirrors `dma_if_w_n_down_ch0_regs.h`; only the instance prefix and address base differ, so shared software paths can likely target both with parameterized register definitions.
- Connects to platform policy through the range-filter and permission-selection families, and to performance/observability flows through E2E counters and rate-limit registers.

## Risks
- North/south confusion is easy because the register families are identical and only the prefix/base address changes.
- The combination of remap tables, rate limiting, and access filters means a functional failure can come from several layers at once.
- The `RANGE_SEC_*` and `RANGE_PRIV_*` tables are wide and repetitive, increasing the chance of incomplete programming or index skew between low/high base and mask words.
- Hardware counter and wrap registers may retain state across experiments, so software must treat them as live instrumentation rather than static configuration.

## Test/build signals
- Build signal: constant-only header with no parsing complexity beyond macro expansion.
- Completeness signal: full mirrored table families indicate the south channel 0 instance was generated from the same complete `RTR_CTRL` template as the north-side files.
- Runtime signal: successful integration would show expected traffic accounting in E2E counters and predictable hits in secure/privileged filter diagnostics when exercised.
