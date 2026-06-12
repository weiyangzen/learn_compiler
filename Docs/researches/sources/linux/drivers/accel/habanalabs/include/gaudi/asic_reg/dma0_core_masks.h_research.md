# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma0_core_masks.h

## Purpose
This auto-generated header provides the bitfield definitions for the Gaudi `DMA0_CORE` register block. It translates the raw DMA engine register map into named shift/mask pairs for enable/flush control, multidimensional transfer geometry, commit semantics, security properties, AXI tuning, rate limiting, and error reporting.

## Important APIs/data structures
- Engine control fields:
  - `DMA0_CORE_CFG_0_EN_*`
  - `DMA0_CORE_CFG_1_HALT_*`, `FLUSH_*`, `SB_FORCE_MISS_*`
- Address and transfer geometry fields:
  - `DMA0_CORE_SRC_BASE_*`, `DST_BASE_*`
  - `DMA0_CORE_SRC_TSIZE_n_*`, `SRC_STRIDE_n_*`
  - `DMA0_CORE_DST_TSIZE_n_*`, `DST_STRIDE_n_*`
  - `DMA0_CORE_TE_NUMROWS_*`
- Commit fields:
  - `DMA0_CORE_COMMIT_WR_COMP_EN_*`
  - `TRANSPOSE_*`, `DTYPE_*`, `LIN_*`, `MEM_SET_*`, `COMPRESS_*`, `DECOMPRESS_*`
  - `CTX_ID_*`
- Completion-writeback fields:
  - `DMA0_CORE_WR_COMP_WDATA_*`
  - `WR_COMP_ADDR_LO_*`, `WR_COMP_ADDR_HI_*`, `WR_COMP_AWUSER_31_11_*`
- Security and protection fields:
  - `DMA0_CORE_PROT_VAL_*`, `PROT_ERR_VAL_*`
  - `DMA0_CORE_SECURE_PROPS_ASID_*`, `MMBP_*`
  - `DMA0_CORE_NON_SECURE_PROPS_ASID_*`, `MMBP_*`
- AXI and throttling fields:
  - `DMA0_CORE_RD_MAX_OUTSTAND_*`, `RD_MAX_SIZE_*`, `RD_ARCACHE_*`, `RD_ARUSER_31_11_*`
  - `DMA0_CORE_WR_MAX_OUTSTAND_*`, `WR_MAX_AWID_*`, `WR_AWCACHE_*`, `WR_AWUSER_31_11_*`
  - `DMA0_CORE_RD_RATE_LIM_CFG_*`, `WR_RATE_LIM_CFG_*`
- Error/status fields:
  - `DMA0_CORE_ERR_CFG_*`
  - `DMA0_CORE_ERR_CAUSE_*` bits for HBW/LBW read/write and descriptor-path faults
  - status/debug counters later in the file

## Control flow
- This header contains no executable code; its control flow is the configuration flow implied for DMA programming.
- Driver code should compose register values by shifting input values into the named positions and masking them before writing the corresponding `mmDMA0_CORE_*` register addresses from the companion regs header.
- A normal DMA sequence implied by the fields is:
  - enable/configure the engine;
  - program source/destination base addresses plus multidimensional sizes/strides;
  - configure AXI limits, security properties, and optional rate limiting;
  - set completion-writeback parameters;
  - issue the `COMMIT` word with mode bits and context ID;
  - inspect error/status fields if execution fails.

## Dependencies
- Intended to be used with `dma0_core_regs.h`, which supplies the register addresses corresponding to these field definitions.
- Depends conceptually on generic bitfield helper patterns in the rest of the driver, though it declares no code-level dependencies itself.

## Integration points
- Consumed by DMA-engine bring-up and submission code that needs symbolic access to `DMA0_CORE` control words.
- The `COMMIT` and completion-writeback fields tie this header to queue-manager or command-processor code that triggers DMA execution.
- The secure/non-secure property fields connect it to MMU/ASID policy and any security model enforced elsewhere in the Gaudi driver.

## Risks
- Generated masks are only as safe as the code using them. Callers can still overrun field widths or combine incompatible mode bits if they do not validate inputs.
- The `COMMIT` register mixes operational mode bits with context identity, making accidental bit overlap particularly costly.
- Security-property and protection fields are low-level controls; incorrect values can create privilege or translation bugs that are difficult to diagnose from symptoms alone.

## Test/build signals
- Build-time breakage is likely if the register generator changes symbol names or removes fields used by DMA code.
- Runtime validation comes from correct DMA execution across linear, multidimensional, memset, transpose, compress, and decompress modes.
- Error-cause fields provide a direct post-failure signal path; tests that intentionally provoke invalid addresses or descriptor issues should observe the matching `ERR_CAUSE` bits.
