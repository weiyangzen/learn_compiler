# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma3_core_regs.h

## Purpose
This file defines the register offsets for the `DMA3_CORE` engine, another instance of the Gaudi `DMA_CORE` prototype. It exists so low-level software can program DMA3 transfers, control transaction policy, collect completion notifications, and inspect fault/debug state.

## Important APIs/data structures
The header’s constants break into the same functional groups as other core DMA instances.

- Engine configuration: `mmDMA3_CORE_CFG_0`, `CFG_1`, `LBW_MAX_OUTSTAND`, `TE_NUMROWS`, `PROT`.
- Source/destination address registers: `SRC_BASE_LO/HI`, `DST_BASE_LO/HI`.
- Multidimensional transfer shape: `SRC_TSIZE_{0..4}`, `SRC_STRIDE_{1..4}`, `DST_TSIZE_{0..4}`, `DST_STRIDE_{1..4}`.
- Commit and completion writeback: `COMMIT`, `WR_COMP_WDATA`, `WR_COMP_ADDR_LO/HI`, `WR_COMP_AWUSER_31_11`.
- Transaction tuning: `SECURE_PROPS`, `NON_SECURE_PROPS`, `RD_MAX_OUTSTAND`, `RD_MAX_SIZE`, `RD_ARCACHE`, `RD_ARUSER_31_11`, `RD_INFLIGHTS`, `WR_MAX_OUTSTAND`, `WR_MAX_AWID`, `WR_AWCACHE`, `WR_AWUSER_31_11`, `WR_INFLIGHTS`.
- Fault/status/debug: `RD_RATE_LIM_CFG_*`, `WR_RATE_LIM_CFG_*`, `ERR_CFG`, `ERR_CAUSE`, `ERRMSG_*`, `STS0`, `STS1`, `RD_DBGMEM_*`, `DBG_*`.

## Control flow
The header is declarative, but the hardware usage pattern is clear.

1. Configure global transfer behavior and AXI limits.
2. Program source and destination bases plus dimensional sizes/strides.
3. Set optional completion writeback and user attributes.
4. Launch the operation with `COMMIT`.
5. Read status, error, inflight, and debug registers to confirm or diagnose execution.

## Dependencies
Practical use depends on external MMIO and DMA submission code:

- Gaudi driver logic that selects DMA3’s MMIO base and writes these offsets.
- Software descriptors or command builders that map higher-level operations onto the size/stride registers.
- Queue-manager code that schedules work onto the DMA3 engine.

## Integration points
`DMA3_CORE` is one member of a repeated DMA engine array.

- It pairs naturally with `DMA3_QM`, which should be responsible for feeding work into this core.
- Its completion writeback registers integrate with interrupt or polling paths in the driver.
- Its protection, cache, and rate-limit registers connect DMA3 behavior to broader system QoS and security policy.

The only substantive distinction from sibling core headers is the engine-local address base starting at `0x560000`.

## Risks
- Because the file only lists offsets, the burden of correct sequencing and field encoding sits entirely in the caller.
- Misuse of dimensional size/stride registers can lead to subtle memory corruption rather than immediate failures.
- Outstanding/inflight and cache controls can create performance pathologies that are hard to distinguish from queueing problems elsewhere in the DMA stack.
- Error-message registers provide a narrow forensic window; if software fails to sample them promptly, root cause may be lost.

## Test/build signals
- Build signal: no compile-time complexity beyond symbol expansion.
- Consistency signal: the register set exactly mirrors DMA2/DMA4-DMA7, indicating a stable generated interface.
- Runtime signal: healthy operation would show transfer progress after `COMMIT`, valid completion writebacks, and stable `STS*` without sticky `ERR_CAUSE`.
