# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma1_core_regs.h

## Purpose
This auto-generated header assigns MMIO addresses for the Gaudi `DMA1_CORE` block. It is the second-engine counterpart to `dma0_core_regs.h`, exposing the same programming model for a distinct DMA core instance at a different base address.

## Important APIs/data structures
- Configuration and geometry registers mirror DMA0:
  - `mmDMA1_CORE_CFG_0`, `CFG_1`, `LBW_MAX_OUTSTAND`
  - `SRC_BASE_LO/HI`, `DST_BASE_LO/HI`
  - `SRC_TSIZE_0..4`, `SRC_STRIDE_1..4`
  - `DST_TSIZE_0..4`, `DST_STRIDE_1..4`
- Execution/completion registers:
  - `mmDMA1_CORE_COMMIT`
  - `WR_COMP_WDATA`, `WR_COMP_ADDR_LO`, `WR_COMP_ADDR_HI`, `WR_COMP_AWUSER_31_11`
  - `TE_NUMROWS`
- Security/performance registers:
  - `PROT`, `SECURE_PROPS`, `NON_SECURE_PROPS`
  - `RD_MAX_OUTSTAND`, `RD_MAX_SIZE`, `RD_ARCACHE`, `RD_ARUSER_31_11`, `RD_INFLIGHTS`
  - `WR_MAX_OUTSTAND`, `WR_MAX_AWID`, `WR_AWCACHE`, `WR_AWUSER_31_11`, `WR_INFLIGHTS`
  - `RD_RATE_LIM_CFG_0/1`, `WR_RATE_LIM_CFG_0/1`
- Error/debug registers:
  - `ERR_CFG`, `ERR_CAUSE`, `ERRMSG_ADDR_LO/HI`, `ERRMSG_WDATA`
  - `STS0`, `STS1`
  - `RD_DBGMEM_*` and `DBG_*` counters

## Control flow
- No executable logic is present; this file supplies addresses for the DMA1 instance.
- Expected runtime flow is identical to DMA0:
  - configure engine and transfer geometry;
  - set security/AXI policy;
  - issue work via `COMMIT`;
  - inspect status, inflights, and error/debug registers as needed.

## Dependencies
- Designed to pair conceptually with the same field semantics used for DMA0. In practice, consuming code will often reuse DMA-core helper logic with a different register base.
- Standalone as a generated header with only preprocessor guards.

## Integration points
- Included by driver code that manages the second DMA engine on Gaudi.
- Important for any abstraction layer that iterates over DMA cores and needs per-instance register bases.
- The strong one-to-one correspondence with `DMA0_CORE` makes it a natural target for templated or table-driven driver logic.

## Risks
- The near-identity with DMA0 invites accidental copy/paste bugs where code still references `DMA0` symbols while intending to program DMA1.
- Because only addresses are defined here, consuming code must ensure it also applies the correct field encodings for each register.
- Generated duplication across DMA engines can obscure whether both engines are truly symmetric on all hardware revisions; callers should not assume symmetry without checking the surrounding driver logic.

## Test/build signals
- Build-time issues show up when generic DMA helper code expects a symbol set that diverges between engine instances.
- Runtime validation should confirm that DMA1 can execute the same classes of transfers and expose the same status/debug behavior as DMA0.
- Comparing DMA0 and DMA1 behavior under the same workload is a useful regression signal because this header intentionally mirrors the first core with only base-address changes.
