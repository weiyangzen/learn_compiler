# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma2_core_regs.h

## Purpose
This auto-generated header defines the MMIO register offsets for the `DMA2_CORE` hardware block. The registers cover transfer descriptor programming, multidimensional source/destination geometry, completion writeback, protection properties, rate limiting, error capture, and low-level debug counters.

## Important APIs/data structures
The register constants are the programming interface for one DMA core instance.

- Core configuration: `mmDMA2_CORE_CFG_0`, `CFG_1`, `LBW_MAX_OUTSTAND`, `TE_NUMROWS`, `PROT`.
- Address programming: `SRC_BASE_LO/HI`, `DST_BASE_LO/HI`.
- Transfer geometry: `SRC_TSIZE_{0..4}`, `SRC_STRIDE_{1..4}`, `DST_TSIZE_{0..4}`, `DST_STRIDE_{1..4}`. The presence of dimensions `0..4` implies support for multidimensional DMA descriptors.
- Dispatch/completion: `COMMIT`, `WR_COMP_WDATA`, `WR_COMP_ADDR_LO/HI`, `WR_COMP_AWUSER_31_11`.
- Access properties and outstanding transaction controls: `SECURE_PROPS`, `NON_SECURE_PROPS`, `RD_MAX_OUTSTAND`, `RD_MAX_SIZE`, `RD_ARCACHE`, `RD_ARUSER_31_11`, `RD_INFLIGHTS`, `WR_MAX_OUTSTAND`, `WR_MAX_AWID`, `WR_AWCACHE`, `WR_AWUSER_31_11`, `WR_INFLIGHTS`.
- Rate limiting and error reporting: `RD_RATE_LIM_CFG_*`, `WR_RATE_LIM_CFG_*`, `ERR_CFG`, `ERR_CAUSE`, `ERRMSG_ADDR_LO/HI`, `ERRMSG_WDATA`, `STS0`, `STS1`.
- Debug memory and counters: `RD_DBGMEM_*`, `DBG_HBW_AXI_AR_CNT`, `DBG_HBW_AXI_AW_CNT`, `DBG_LBW_AXI_AW_CNT`, `DBG_DESC_CNT`, `DBG_STS`, `DBG_RD_DESC_ID`, `DBG_WR_DESC_ID`.

## Control flow
The header has no code, but the register naming implies the DMA-core programming flow.

1. Set configuration, protection, security, and outstanding transaction limits.
2. Program source/destination bases and transfer extents/strides for up to five dimensions.
3. Optionally configure completion writeback so software can be notified when the transfer finishes.
4. Trigger execution through `COMMIT`.
5. Poll or inspect `STS0`, `STS1`, inflight counters, and debug registers; on failure, read `ERR_CAUSE` and `ERRMSG_*`.

## Dependencies
The file is self-contained, but meaningful use depends on:

- Driver code that maps the DMA2 core MMIO window and writes these offsets.
- Descriptor-building logic that interprets the transfer size/stride registers correctly.
- Queue-manager or scheduler logic elsewhere that feeds work to `DMA2_CORE`.

The header also implicitly depends on hardware/firmware agreement that `DMA2_CORE` lives at the `0x540000` register base.

## Integration points
`DMA2_CORE` integrates with:

- DMA submission paths that translate software copy/fill jobs into core register programming.
- Completion handling paths via the write-completion address and data registers.
- Systemwide QoS and protection policy through AXI cache/user and secure/non-secure property registers.
- Debug and telemetry tooling that reads the AXI and descriptor counters.

Its register shape matches the other `DMA*_CORE` headers, making it one interchangeable engine instance in a larger multi-DMA Gaudi subsystem.

## Risks
- The header exposes raw dimensional programming without documenting valid stride/size combinations; callers can misprogram transfers silently until `ERR_CAUSE` reports a fault.
- Completion writeback addresses are software-supplied, so bad address programming can corrupt memory or hide completion events.
- Read/write outstanding and rate-limit registers affect performance and system pressure; overly aggressive values can destabilize neighboring traffic.
- Debug-memory registers are present with little context and should not be used casually in functional paths.

## Test/build signals
- Build signal: the file is a plain list of constants and should preprocess cleanly with no additional dependencies.
- Structural signal: the register families align exactly with the `DMA_CORE` prototype used by DMA3-DMA7, suggesting generator consistency.
- Runtime signal: successful DMA2 bring-up would show `COMMIT`-triggered activity, sane `RD_INFLIGHTS`/`WR_INFLIGHTS`, completion writeback delivery, and no sticky `ERR_CAUSE`.
