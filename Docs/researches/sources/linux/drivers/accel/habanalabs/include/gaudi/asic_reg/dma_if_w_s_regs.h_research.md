# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_w_s_regs.h

## Purpose
This header is the west-south counterpart of the Gaudi DMA interface register map. It provides symbolic MMIO offsets for the `DMA_IF_W_S` block so driver code can configure HBM credit handling, throttling, and access-policy windows for SOB and DMA request sources on the south-facing west DMA path.

## Important APIs/data structures
- The exported interface is a flat macro namespace: `mmDMA_IF_W_S_*`.
- Core register families mirror the north variant exactly:
  `HBM0/1_{WR,RD}_CRED_CNT`,
  `HBM_LIMITER_[0..3]`,
  `HBM_ALMOST_EN_[0..1]`,
  `HBM_CRED_EN_[0..1]`.
- Access-control table families:
  `SOB_MIN/MAX_{RPROT,WPROT,RPRIV,WPRIV}_[0..15]`,
  `DMA0_MIN/MAX_{RPROT,WPROT,RPRIV,WPRIV}_[0..15]`,
  `DMA1_MIN/MAX_{RPROT,WPROT,RPRIV,WPRIV}_[0..15]`.
- Diagnostic hit registers:
  `SOB_HIT_*`, `DMA0_HIT_*`, `DMA1_HIT_*`.
- Integration and tuning registers:
  `HBM_BIN`, `MME_BIN`, `TPC_BIN`, `DMA_BIN`, `SOB_CG_EN`, `HBM_I2C_ADDR_[0..4]`, `HBM_MISC`.
- All offsets live in the `0x480000`-`0x480834` space, showing that this block is address-mirrored rather than structurally different from the north version.

## Control flow
The file contains no executable control flow. Its register layout implies the software control sequence:
1. Set HBM credits and limiter/almost-full thresholds.
2. Program SOB and DMA permission/privilege windows across 16 indexed slots per family.
3. Enable or inspect classification/binning-related knobs for HBM/MME/TPC/DMA behavior.
4. Use `HIT_*` registers as postmortem feedback when accesses violate the configured ranges.

From a maintenance standpoint, the control flow is “table driven”: client code typically loops over the indexed macro families when loading policy tables.

## Dependencies
- No C includes or structs; this is a standalone generated macro header.
- Depends on driver-side register access helpers and a hardware-specific initialization path to give the macros meaning.
- Shares a generation template with `dma_if_w_n_regs.h`; only the instance prefix and base addresses differ.

## Integration points
- Consumed by the habanalabs Gaudi driver wherever the south-side west DMA interface is initialized or debugged.
- Forms a mirrored pair with `dma_if_w_n_regs.h`; code that abstracts over north vs. south can often substitute the base macro prefix while keeping the same programming logic.
- Complements downstream south-channel router headers `dma_if_w_s_down_ch0_regs.h` and `dma_if_w_s_down_ch1_regs.h`, which expose per-channel controls below this top-level DMA interface layer.

## Risks
- The near-perfect symmetry with the north header makes variant mixups likely; including or referencing `W_N` symbols when targeting `W_S` would compile but hit the wrong MMIO window.
- Large indexed permission tables are easy to partially program or index incorrectly, especially when loops derive register names indirectly.
- The header expresses only register addresses, not reset values, bitfields, or access ordering constraints, so software must source those details elsewhere.
- Since the file is generated, any manual corrections here would be fragile and likely lost during regeneration.

## Test/build signals
- Build signal: macro-only header with no compile-time complexity.
- Structural signal: one-to-one parity with `dma_if_w_n_regs.h` suggests the generation data is consistent across mirrored hardware blocks.
- Runtime signal: correct usage should produce stable credit accounting and coherent `HIT_*` fault indicators; incorrect block selection would likely surface as missing effect or misrouted accesses rather than compilation errors.
