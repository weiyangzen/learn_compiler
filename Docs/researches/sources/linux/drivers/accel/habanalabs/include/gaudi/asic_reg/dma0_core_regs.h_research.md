# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma0_core_regs.h

## Purpose
This auto-generated header assigns MMIO offsets for Gaudi's `DMA0_CORE` block. It is the address companion to `dma0_core_masks.h`, covering the full programming surface for one DMA engine: configuration, source/destination geometry, commit, completion writeback, protection/security, AXI tuning, error capture, and debug counters.

## Important APIs/data structures
- Core configuration registers: `mmDMA0_CORE_CFG_0`, `mmDMA0_CORE_CFG_1`, `mmDMA0_CORE_LBW_MAX_OUTSTAND`
- Addressing and geometry registers:
  - `mmDMA0_CORE_SRC_BASE_LO`, `SRC_BASE_HI`
  - `mmDMA0_CORE_DST_BASE_LO`, `DST_BASE_HI`
  - `mmDMA0_CORE_SRC_TSIZE_0..4`, `SRC_STRIDE_1..4`
  - `mmDMA0_CORE_DST_TSIZE_0..4`, `DST_STRIDE_1..4`
- Execution and completion registers:
  - `mmDMA0_CORE_COMMIT`
  - `mmDMA0_CORE_WR_COMP_WDATA`
  - `mmDMA0_CORE_WR_COMP_ADDR_LO`, `WR_COMP_ADDR_HI`
  - `mmDMA0_CORE_WR_COMP_AWUSER_31_11`
- Security/performance registers:
  - `mmDMA0_CORE_PROT`
  - `mmDMA0_CORE_SECURE_PROPS`, `NON_SECURE_PROPS`
  - `mmDMA0_CORE_RD_MAX_OUTSTAND`, `RD_MAX_SIZE`, `RD_ARCACHE`, `RD_ARUSER_31_11`
  - `mmDMA0_CORE_WR_MAX_OUTSTAND`, `WR_MAX_AWID`, `WR_AWCACHE`, `WR_AWUSER_31_11`
  - `mmDMA0_CORE_RD_RATE_LIM_CFG_0/1`, `WR_RATE_LIM_CFG_0/1`
- Error/debug registers:
  - `mmDMA0_CORE_ERR_CFG`, `ERR_CAUSE`, `ERRMSG_ADDR_LO`, `ERRMSG_ADDR_HI`, `ERRMSG_WDATA`
  - `mmDMA0_CORE_STS0`, `STS1`
  - debug memory and counter registers such as `mmDMA0_CORE_RD_DBGMEM_*` and `mmDMA0_CORE_DBG_*`

## Control flow
- The file itself has no executable flow; runtime code writes these addresses in a predictable DMA-programming sequence.
- Typical usage is:
  - configure engine state and outstanding limits;
  - write source/destination base addresses plus shape/stride registers;
  - configure security and AXI behavior;
  - optionally arm completion writeback;
  - launch work with `mmDMA0_CORE_COMMIT`;
  - poll `STS*`, `RD/WR_INFLIGHTS`, or inspect `ERR_*` and debug counters afterward.

## Dependencies
- Usually paired with `dma0_core_masks.h`, which provides the bit layout for values written to these addresses.
- Independent as a generated address table; it contains no code and no external includes beyond standard header guards.

## Integration points
- Included anywhere the Gaudi driver programs DMA0 directly or references its debug/error state.
- The address set integrates with queue-manager or command-processor code that emits DMA work, with MMU/security code that sets ASID/MMBP fields, and with diagnostics that inspect the debug counters.
- The presence of debug memory read/write registers indicates integration with low-level bring-up or failure-analysis tooling.

## Risks
- Address headers offer no semantic safety. A caller can write a valid value to the wrong register and still compile cleanly.
- This file mirrors one engine instance only. Code that assumes it is generic across DMA engines could accidentally hard-code DMA0 offsets.
- Because it is generated, manual changes are inappropriate and would likely be lost on regeneration.

## Test/build signals
- Symbol-level compile errors are the main build-time signal if upstream register definitions change.
- Runtime signals include successful DMA launches, sensible inflight counters, and actionable `ERR_*` register contents after induced failures.
- The debug register cluster at offsets `0x500200+` provides a clear post-silicon validation path for tests that need to inspect descriptor progress or AXI activity.
