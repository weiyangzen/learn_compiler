# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_core_regs.h

## Purpose
This header maps the top-level `DCORE0_EDMA0_CORE` DMA-core register bank, the control/status plane for EDMA0 in DCORE0.

## Important APIs/data structures
- Global control: `mmDCORE0_EDMA0_CORE_CFG_0`, `CFG_1`, `PROT`, `CKG`.
- HBW/LBW read/write tuning: `RD_*`, `WR_*`, `WR_COMP_*`.
- Error capture: `ERR_CFG`, `ERR_CAUSE`, `ERRMSG_ADDR_LO/HI`, `ERRMSG_WDATA`.
- Status capture: `STS0`, `STS1`, `STS_RD_CTX_*`, `STS_RD_HB_AXI_ADDR_*`, `STS_WR_CTX_*`, `STS_WR_HB_AXI_ADDR_*`.
- Power/debug/observability: `PWRLP_CFG`, `PWRLP_STS`, `DBG_*`, `E2E_CRED_ASYNC_CFG`, `DBG_APB_ENABLER`, `L2H_*`, `IDLE_IND_MASK`, `APB_ENABLER`.
- Address span: `0x41CB000` through `0x41CBE34`, 67 registers.

## Control flow
The block supports a conventional DMA-core lifecycle:
1. Configure global engine settings and AXI path limits.
2. Program contexts in the context bank and make them live.
3. Observe status, debug, and error capture registers as work executes.
4. Quiesce or debug the block using power, idle, and APB-related registers.

## Dependencies
- Field encodings are in `dcore0_edma0_core_masks.h`.
- Per-context programming uses `dcore0_edma0_core_ctx_regs.h`.
- AXUSER attributes use `dcore0_edma0_core_ctx_axuser_regs.h`.

## Integration points
- EDMA0 initialization and runtime tuning.
- Descriptor execution and recovery paths.
- Debug infrastructure comparing current context state against captured failing addresses.

## Risks
- The register layout strongly resembles other DMA cores; accidental base-address reuse across blocks is a realistic hazard.
- Debug/idle/APB controls can alter visibility, so dump code should avoid perturbing a live block.

## Test/build signals
- Build signal: macro-only header.
- Runtime signal: EDMA traffic, fault injection, and status-dump consistency.
