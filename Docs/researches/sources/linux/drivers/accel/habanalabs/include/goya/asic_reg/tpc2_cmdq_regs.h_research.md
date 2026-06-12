# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc2_cmdq_regs.h

## Purpose
This header supplies the MMIO addresses for the `TPC2_CMDQ` block. It is the command-queue address map for TPC2, covering global state, completion queue control, command-processor messaging, local DMA offsets, fence state, and queue-buffer debug access.

## Important APIs/Data Structures
Important register families include `mmTPC2_CMDQ_GLBL_*` for top-level configuration and error/status capture; `CQ_CFG*`, `CQ_PTR_*`, `CQ_TSIZE`, `CQ_CTL`, `CQ_STS*`, and `CQ_RD_RATE_LIM_*` for completion queue setup and observation; `CP_MSG_BASE*` and `CP_LDMA_*` for command-processor side-channel memory mapping; `CP_FENCE*`, `CP_STS`, `CP_CURRENT_INST_*`, `CP_BARRIER_CFG`, and `CP_DBG_0` for synchronization and observability; and `CQ_BUF_ADDR`/`CQ_BUF_RDATA` for raw queue-buffer reads.

## Control Flow
The address ordering reflects an expected usage pattern. Driver code selects the global block first, then the completion queue region, then the command-processor region, and finally the queue-buffer inspection window. The file itself does not encode field semantics, so the operational flow depends on pairing these offsets with the proper CMDQ bit definitions elsewhere in the driver.

## Dependencies
This address map depends on companion mask definitions for the CMDQ prototype and on generic MMIO helpers. It also depends on correct instance selection, because the `TPC2_CMDQ` layout is structurally similar to `TPC1_CMDQ` and `TPC3_CMDQ` but uses a different base range.

## Integration Points
The file integrates with TPC2 completion handling, CP message exchange, LDMA-assisted side operations, and debug paths that need to inspect queue contents during hangs or faults. It is part of the per-instance execution plumbing rather than the kernel configuration surface itself.

## Risks
The strongest risk is misaddressing a neighboring TPC instance or confusing this CMDQ block with `TPC2_QM`. Another risk is incorrectly assuming all queue-related registers are safe to reuse across blocks because the naming is parallel; the different bases encode distinct hardware units.

## Test/Build Signals
Direct build coverage is inclusion only. Structurally, the map is coherent: base at `0xE89000`, CQ cluster near `0xE890B0`, CP cluster near `0xE89120`, and buffer-debug registers at the end of the block.
