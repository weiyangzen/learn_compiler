# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma7_core_regs.h

## Purpose
This header defines the register offsets for `DMA7_CORE`, the highest-numbered DMA core in the provided subset. It enables software to configure DMA7 transfer geometry and addresses, issue work, program completion writebacks, manage transaction policy, and inspect debug/error state.

## Important APIs/data structures
The register API is the same `DMA_CORE` template used by the other core headers.

- Configuration registers: `mmDMA7_CORE_CFG_0`, `CFG_1`, `LBW_MAX_OUTSTAND`, `TE_NUMROWS`, `PROT`.
- Address registers: `SRC_BASE_LO/HI`, `DST_BASE_LO/HI`.
- Multidimensional size/stride registers: `SRC_TSIZE_{0..4}`, `SRC_STRIDE_{1..4}`, `DST_TSIZE_{0..4}`, `DST_STRIDE_{1..4}`.
- Execution/completion: `COMMIT`, `WR_COMP_WDATA`, `WR_COMP_ADDR_LO/HI`, `WR_COMP_AWUSER_31_11`.
- Transaction policy and security: `SECURE_PROPS`, `NON_SECURE_PROPS`, `RD_MAX_OUTSTAND`, `RD_MAX_SIZE`, `RD_ARCACHE`, `RD_ARUSER_31_11`, `RD_INFLIGHTS`, `WR_MAX_OUTSTAND`, `WR_MAX_AWID`, `WR_AWCACHE`, `WR_AWUSER_31_11`, `WR_INFLIGHTS`.
- Status, rate limiting, and debug: `RD_RATE_LIM_CFG_*`, `WR_RATE_LIM_CFG_*`, `ERR_CFG`, `ERR_CAUSE`, `ERRMSG_*`, `STS0`, `STS1`, `RD_DBGMEM_*`, `DBG_*`.

## Control flow
The register map implies a standard execution sequence.

1. Configure DMA7 policy, protection, and outstanding transaction limits.
2. Program source/destination bases and up to five transfer dimensions.
3. Set completion writeback parameters if software needs a memory-resident completion signal.
4. Trigger the transfer by writing `COMMIT`.
5. Observe status, inflight counters, and debug registers, and fall back to `ERR_*` registers on failure.

## Dependencies
Functional use requires external support:

- Driver MMIO plumbing for the DMA7 core address space.
- Scheduling logic that chooses DMA7 as the execution target.
- Field-level programming knowledge not present in this offset-only header.

## Integration points
`DMA7_CORE` is a peer of DMA2-DMA6 cores and should integrate with:

- A matching queue-manager front end outside the provided file list.
- Completion handling code via the write-completion registers.
- Shared system QoS/security infrastructure through its cache, user, and rate-limit registers.

Its instance-specific register base is `0x5E0000`.

## Risks
- The lack of inline documentation makes it easy to misread `TSIZE_0` versus `TSIZE_1..4` semantics during descriptor construction.
- Completion writeback and destination address programming are direct memory-affecting controls, so invalid values can have broad impact.
- Performance tuning and correctness debugging may be hard because the same symptoms can originate in either this core or its upstream queue manager.
- Error reporting is limited to a small set of sticky registers, so software must capture failure context promptly.

## Test/build signals
- Build signal: the header is only symbolic constants and should preprocess cleanly.
- Template signal: DMA7 matches the same generated `DMA_CORE` structure as the other provided core instances.
- Runtime signal: expected signs of correctness are transfer progress after `COMMIT`, valid completion signaling, and no `ERR_CAUSE` accumulation.
