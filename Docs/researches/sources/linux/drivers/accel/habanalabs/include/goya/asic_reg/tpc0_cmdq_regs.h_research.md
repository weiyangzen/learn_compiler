# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_cmdq_regs.h

## Purpose
This auto-generated header assigns MMIO offsets to the Goya `TPC0_CMDQ` register block. It is the address catalog for the TPC0 command queue hardware instance, covering global queue control, completion queue state, command-processor side channels, LDMA staging, fence bookkeeping, and debug buffer access.

## Important APIs/Data Structures
The primary interface is the ordered macro map beginning at `mmTPC0_CMDQ_GLBL_CFG0` (`0xE09000`). Important address families are the `GLBL_*` registers for enable, protection, error capture, and status; the `CQ_*` registers for completion queue configuration, pointer/state shadowing, rate limiting, and FIFO depth; the `CP_MSG_BASE*` and `CP_LDMA_*` registers for command-processor messaging and local DMA offsets; the `CP_FENCE*`, `CP_STS`, `CP_CURRENT_INST_*`, and `CP_BARRIER_CFG` registers for synchronization and observability; and `CQ_BUF_ADDR`/`CQ_BUF_RDATA` for direct inspection of the queue buffer contents.

## Control Flow
The file contains no logic, but the register ordering shows the operational flow. Driver code first addresses the global configuration range, then the completion queue region, then the command-processor region, and finally the buffer-debug registers. In practice, software would select these addresses, combine them with the field definitions from the companion mask header, program the CQ and CP state, and later read back the status and debug addresses to confirm progress or diagnose failures.

## Dependencies
This header is coupled to `tpc0_cmdq_masks.h`, which supplies the bitfield meanings for the raw addresses declared here. It also depends on the surrounding driver stack to choose the TPC0 instance deliberately rather than another TPC block, because the only distinction encoded locally is the base address range.

## Integration Points
These macros are consumed anywhere the driver needs to submit or observe work through TPC0’s command queue path. They bridge scheduler-side software, MMIO helpers, completion tracking buffers in memory, and synchronization/fence handling around TPC execution. The CP and LDMA-related addresses are especially central for any path that emits command-processor operations rather than just passive queue polling.

## Risks
Because the file is only addresses, the main risk is selecting the wrong block or wrong family within the block. Confusing the `TPC0_CMDQ` base with `TPC0_QM` or another TPC instance would direct writes into unrelated hardware. The dense sequence of near-identical queue and fence registers also makes copy-paste mistakes likely in consumers.

## Test/Build Signals
Build-time signals are limited to successful preprocessing and use of the macros in driver code. The address map itself shows a coherent structure: contiguous global registers at the `0xE09000` base, a clustered CQ region near `0xE090B0`, a CP region beginning near `0xE09120`, and dedicated buffer-inspection registers at `0xE09308` and `0xE0930C`.
