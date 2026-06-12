# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma4_core_regs.h

## Purpose
This header describes the MMIO register map for the `DMA4_CORE` block. It provides the fixed offsets needed to program DMA4 transfers, select security and AXI behavior, issue completion writebacks, and inspect operational or error state.

## Important APIs/data structures
The register set follows the standard Gaudi `DMA_CORE` pattern.

- Configuration and limits: `mmDMA4_CORE_CFG_0`, `CFG_1`, `LBW_MAX_OUTSTAND`, `TE_NUMROWS`, `PROT`.
- Source/destination base registers: `SRC_BASE_LO/HI`, `DST_BASE_LO/HI`.
- Transfer geometry: `SRC_TSIZE_{0..4}`, `SRC_STRIDE_{1..4}`, `DST_TSIZE_{0..4}`, `DST_STRIDE_{1..4}`.
- Kick/completion path: `COMMIT`, `WR_COMP_WDATA`, `WR_COMP_ADDR_LO/HI`, `WR_COMP_AWUSER_31_11`.
- Read/write traffic policy: `SECURE_PROPS`, `NON_SECURE_PROPS`, `RD_MAX_OUTSTAND`, `RD_MAX_SIZE`, `RD_ARCACHE`, `RD_ARUSER_31_11`, `RD_INFLIGHTS`, `WR_MAX_OUTSTAND`, `WR_MAX_AWID`, `WR_AWCACHE`, `WR_AWUSER_31_11`, `WR_INFLIGHTS`.
- Rate limiting, errors, and diagnostics: `RD_RATE_LIM_CFG_*`, `WR_RATE_LIM_CFG_*`, `ERR_CFG`, `ERR_CAUSE`, `ERRMSG_*`, `STS0`, `STS1`, `RD_DBGMEM_*`, `DBG_*`.

## Control flow
The intended programming sequence mirrors the other DMA cores.

1. Configure core policy and transaction limits.
2. Load source/destination bases and the multidimensional size/stride registers.
3. Configure completion writeback if software expects a memory-side completion record.
4. Start the operation with `COMMIT`.
5. Observe status/debug or capture fault information through `ERR_CAUSE` and `ERRMSG_*`.

## Dependencies
The header is self-contained but only useful alongside:

- Driver code that selects the DMA4 core MMIO base.
- Higher-level scheduling or descriptor code that knows when and how to use DMA4.
- Documentation or paired field definitions that explain valid bit encodings inside each register.

## Integration points
`DMA4_CORE` participates in the Gaudi DMA engine array and is expected to work with a queue-manager front end.

- Submission logic can target DMA4 when balancing work across engines.
- Completion writeback ties into interrupt or polling completion paths.
- AXI policy and security registers make DMA4 part of the platform-wide traffic and protection model.

Its instance-local address base is `0x580000`.

## Risks
- The dimensional transfer interface is powerful but underdocumented in this file, making invalid geometry programming a practical risk.
- Transaction tuning registers can improve or degrade performance substantially depending on system load.
- Because the file is auto-generated and sparse, developers may treat similarly named fields as interchangeable across read and write paths when they are not.
- Debug registers are present but not explained, increasing the risk of relying on them incorrectly in production logic.

## Test/build signals
- Build signal: macro-only header, no compile-time complexity.
- Generator signal: it matches the exact symbol inventory of the other `DMA*_CORE` files, which suggests low risk of per-instance drift.
- Runtime signal: successful DMA4 use should show activity after `COMMIT`, stable status registers, and no latched error state.
