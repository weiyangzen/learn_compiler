# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_w_n_regs.h

## Purpose
This auto-generated header names the MMIO register offsets for the Gaudi west-north DMA interface block (`DMA_IF_W_N`). It is a register map rather than executable logic: driver code includes it so that reads and writes can target the correct hardware addresses for write/read credit accounting, HBM throttling, and access-policy windows around SOB and DMA clients.

## Important APIs/data structures
- Preprocessor macros are the only API. Every `mmDMA_IF_W_N_*` symbol expands to a fixed register offset in the `0x4C0000`-`0x4C0834` range.
- Credit-control registers:
  `HBM0_WR_CRED_CNT`, `HBM1_WR_CRED_CNT`, `HBM0_RD_CRED_CNT`, `HBM1_RD_CRED_CNT`.
- HBM flow-control and binning registers:
  `HBM_LIMITER_[0..3]`, `HBM_ALMOST_EN_[0..1]`, `HBM_CRED_EN_[0..1]`, `HBM_BIN`, `HBM_I2C_ADDR_[0..4]`, `HBM_MISC`.
- Access-policy tables for SOB and DMA initiators:
  `SOB_MIN/MAX_{RPROT,WPROT,RPRIV,WPRIV}_[0..15]`,
  `DMA0_MIN/MAX_{RPROT,WPROT,RPRIV,WPRIV}_[0..15]`,
  `DMA1_MIN/MAX_{RPROT,WPROT,RPRIV,WPRIV}_[0..15]`.
- Hit or diagnostic registers:
  `SOB_HIT_*`, `DMA0_HIT_*`, `DMA1_HIT_*`.
- Integration classification registers:
  `MME_BIN`, `TPC_BIN`, `DMA_BIN`, `SOB_CG_EN`.

## Control flow
There is no runtime control flow in the header itself. The implied usage pattern in surrounding driver code is:
1. Include the header to gain symbolic names for register offsets.
2. Program credit and limiter registers during block initialization.
3. Fill per-index policy windows for SOB and DMA masters by writing the `MIN`/`MAX` arrays.
4. Inspect `HIT_*` registers when debugging permission faults or unexpected routing behavior.
5. Read binning and HBM-related registers for topology-specific setup or diagnostics.

The ordering encoded in the file is meaningful for humans: generic HBM controls come first, then SOB policy arrays, then DMA0 arrays, DMA1 arrays, hit registers, and finally binning/miscellaneous HBM configuration.

## Dependencies
- Depends on the C preprocessor only; there are no local includes inside the file.
- Operationally depends on MMIO helper code elsewhere in the driver stack that consumes `mmDMA_IF_W_N_*` offsets.
- The file is marked auto-generated, so its contents depend on an external ASIC register-generation pipeline rather than hand-maintained source.

## Integration points
- Included by Gaudi driver code that configures the west-north DMA interface registers.
- Pairs conceptually with `dma_if_w_s_regs.h`, which exposes the mirrored west-south register block with the same register families but a different base address range.
- Likely used alongside per-channel downstream router-control headers such as `dma_if_w_n_down_ch0_regs.h` and `dma_if_w_n_down_ch1_regs.h`, where the top-level DMA interface policy in this file feeds into more detailed downstream channel configuration.

## Risks
- Because the file is generated and contains only numeric offsets, the main failure mode is silent misuse: a wrong macro, wrong index, or wrong north/south variant still compiles but programs the wrong hardware register.
- The repetitive `MIN/MAX` table layout across 16 indices invites copy/paste and off-by-one mistakes in driver code that iterates over the arrays.
- `RPROT/WPROT` and `RPRIV/WPRIV` families encode similar but distinct policy dimensions; mixing them can create access-control bugs that are hard to trace from software alone.
- The header provides no field definitions or comments beyond the block identity, so integrators must infer register semantics from naming conventions or companion documentation.
- Auto-generated files should not be hand-edited; local edits would be overwritten by the generation flow and diverge from the real hardware specification.

## Test/build signals
- Build signal: this header is simple macro text and should compile anywhere it is included, assuming no symbol-name collisions.
- Research signal: the `Prototype: DMA_IF` banner and the strict naming symmetry with `dma_if_w_s_regs.h` indicate this is one instance of a templated register block.
- Validation signal: the contiguous address layout and complete `_[0..15]` tables suggest generation consistency.
- Runtime validation would come from successful MMIO access, expected credit behavior, and meaningful `HIT_*` diagnostics in the consuming driver, not from unit tests inside this file.
