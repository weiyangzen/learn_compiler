# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma5_core_regs.h

## Purpose
This header defines the `DMA5_CORE` register offsets for the Gaudi DMA engine array. It is the low-level interface for programming DMA5 transfers, controlling transaction behavior, receiving completion writebacks, and inspecting debug/error state.

## Important APIs/data structures
The constants fall into predictable `DMA_CORE` groups.

- Configuration: `mmDMA5_CORE_CFG_0`, `CFG_1`, `LBW_MAX_OUTSTAND`, `TE_NUMROWS`, `PROT`.
- Base addresses: `SRC_BASE_LO/HI`, `DST_BASE_LO/HI`.
- Multidimensional transfer description: `SRC_TSIZE_{0..4}`, `SRC_STRIDE_{1..4}`, `DST_TSIZE_{0..4}`, `DST_STRIDE_{1..4}`.
- Dispatch/completion: `COMMIT`, `WR_COMP_WDATA`, `WR_COMP_ADDR_LO/HI`, `WR_COMP_AWUSER_31_11`.
- Traffic/protection controls: `SECURE_PROPS`, `NON_SECURE_PROPS`, `RD_MAX_OUTSTAND`, `RD_MAX_SIZE`, `RD_ARCACHE`, `RD_ARUSER_31_11`, `RD_INFLIGHTS`, `WR_MAX_OUTSTAND`, `WR_MAX_AWID`, `WR_AWCACHE`, `WR_AWUSER_31_11`, `WR_INFLIGHTS`.
- Error and debug: `RD_RATE_LIM_CFG_*`, `WR_RATE_LIM_CFG_*`, `ERR_CFG`, `ERR_CAUSE`, `ERRMSG_*`, `STS0`, `STS1`, `RD_DBGMEM_*`, `DBG_HBW_AXI_*`, `DBG_LBW_AXI_AW_CNT`, `DBG_DESC_CNT`, `DBG_STS`, `DBG_RD_DESC_ID`, `DBG_WR_DESC_ID`.

## Control flow
The register map implies a standard DMA programming sequence.

1. Establish policy through configuration, protection, and read/write tuning registers.
2. Program base addresses and size/stride dimensions for the transfer.
3. Optionally configure completion writeback data and destination.
4. Start the transfer with `COMMIT`.
5. Inspect status, inflights, and debug counters, and sample `ERR_*` if the transfer fails.

## Dependencies
Useful integration requires:

- DMA5-specific MMIO base mapping in the driver.
- Job submission logic that converts software operations into these register writes.
- Queue-manager or scheduler logic that chooses DMA5 as the execution engine.

## Integration points
`DMA5_CORE` fits into the multi-engine DMA subsystem.

- It should be driven by the corresponding queue manager for submitted work.
- Its completion path integrates with polling or interrupt-driven completion handlers.
- Its transaction and security settings connect DMA5 to shared AXI/interconnect policy.

The register block begins at `0x5A0000`.

## Risks
- Because all semantics are encoded in names only, software must already know field layouts and legal combinations.
- Completion writeback can target arbitrary addresses, so misuse can corrupt unrelated memory.
- Read/write tuning registers invite per-engine divergence that can be hard to reason about during performance debugging.
- Debug counters provide symptoms, not causes, so error handling must correlate them with queue-manager state elsewhere.

## Test/build signals
- Build signal: macro header with no syntactic complexity.
- Consistency signal: DMA5 matches the same generated `DMA_CORE` schema as the surrounding instances.
- Runtime signal: successful programming should produce descriptor/debug activity, completion writeback, and clean status/error registers.
