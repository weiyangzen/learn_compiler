# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_kdma_regs.h

## Purpose
This header enumerates MMIO offsets for the top-level `ARC_FARM_KDMA` block, the DMA core that owns configuration, path tuning, error/status capture, power/debug state, and host-facing compare/mask control.

## Important APIs/data structures
- Global control: `mmARC_FARM_KDMA_CFG_0`, `CFG_1`, `PROT`, `CKG`.
- Read/write path tuning across HBW and LBW channels: `RD_*`, `WR_*`, `WR_COMP_*`.
- Error capture: `ERR_CFG`, `ERR_CAUSE`, `ERRMSG_ADDR_LO/HI`, `ERRMSG_WDATA`.
- Status capture: `STS0`, `STS1`, `STS_RD_CTX_*`, `STS_RD_HB_AXI_ADDR_*`, `STS_WR_CTX_*`, `STS_WR_HB_AXI_ADDR_*`, `STS_*_LB_AXI_ADDR`.
- Power/debug: `PWRLP_CFG`, `PWRLP_STS`, `DBG_DESC_CNT`, `DBG_STS`, `DBG_BUF_STS`, `DBG_RD_DESC_ID`, `DBG_WR_DESC_ID`.
- Fabric/APB controls: `APB_DMA_LBW_BASE`, `APB_MSTR_IF_LBW_BASE`, `E2E_CRED_ASYNC_CFG`, `DBG_APB_ENABLER`, `L2H_CMPR_*`, `L2H_MASK_*`, `IDLE_IND_MASK`, `APB_ENABLER`.
- Address span: `0x4E8B000` through `0x4E8BE34`, 67 registers.

## Control flow
The register ordering implies this lifecycle:
1. Enable/configure the KDMA block.
2. Tune AXI read/write limits.
3. Submit work through the separate context bank.
4. On completion or fault, inspect `STS_*`, `ERR_*`, and `DBG_*`.
5. Use `IDLE_IND_MASK` and power/debug controls for quiesce and diagnostics.

## Dependencies
- Uses `arc_farm_kdma_masks.h` for field encodings.
- Works with `arc_farm_kdma_ctx_regs.h` and `arc_farm_kdma_ctx_axuser_regs.h` for per-context programming.
- Clock-domain controls are separated into `arc_farm_kdma_kdma_cgm_regs.h`.

## Integration points
- Driver code that instantiates and configures the ARC-farm DMA engine.
- Context submission and completion handling.
- Postmortem dump code that reconstructs failing read/write context and AXI addresses.

## Risks
- The status bank captures both read and write context metadata; consumers must select the correct side.
- Some registers such as `DBG_APB_ENABLER` and `APB_ENABLER` can affect observability and accessibility, not just behavior.
- Because this is auto-generated, semantic documentation must live in consuming code or external hardware docs.

## Test/build signals
- Build signal: macro resolution only.
- Runtime signal: correct transfer execution, accurate error reporting, and expected idle/debug telemetry.
- Validation should cover both HBW and LBW paths because the register bank exposes separate knobs for each.
