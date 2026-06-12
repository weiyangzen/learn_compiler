# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc3_cmdq_regs.h

## Purpose
This header defines the MMIO offsets for the `TPC3_CMDQ` command-queue block. It is the TPC3 instance’s address map for global command-queue control, completion queue tracking, command-processor side channels, fence/debug state, and raw queue-buffer inspection.

## Important APIs/Data Structures
The important register clusters are `mmTPC3_CMDQ_GLBL_*` for block-wide configuration, protection, error capture, and status; `CQ_CFG*`, `CQ_PTR_*`, `CQ_TSIZE`, `CQ_CTL`, `CQ_STS*`, `CQ_RD_RATE_LIM_*`, and `CQ_IFIFO_CNT` for completion queue management; `CP_MSG_BASE*`, `CP_LDMA_*`, `CP_FENCE*`, `CP_STS`, `CP_CURRENT_INST_*`, `CP_BARRIER_CFG`, and `CP_DBG_0` for command-processor sequencing and observability; and `CQ_BUF_ADDR`/`CQ_BUF_RDATA` for reading queue-buffer contents directly.

## Control Flow
The operational pattern is implied by the address layout. Software enters through the global controls, configures completion queue state, programs command-processor message/LDMA/fence support, and later reads back status or the raw buffer window to diagnose execution issues. The file itself is intentionally dumb data; the higher-level sequence comes from how driver code combines these offsets with shared CMDQ field definitions.

## Dependencies
This header depends on external bitfield definitions for the command-queue prototype and on generic MMIO helpers. It also assumes instance-aware callers, since TPC3’s command queue is structurally parallel to TPC1 and TPC2 but lives at a distinct base address.

## Integration Points
The file integrates with TPC3 completion-handling code, synchronization/fence logic, local DMA side operations, and debug tooling that must inspect queue memory when normal status paths are insufficient. It is one of the hardware-facing pieces that connect scheduler decisions to visible execution state.

## Risks
The risks are mainly wrong-instance and wrong-block selection. `TPC3_CMDQ` looks very similar to the other per-TPC command queues and to the `TPC3_QM`-style blocks elsewhere in the ASIC, so consumers must rely on the named macros instead of ad hoc arithmetic or copy-paste reuse.

## Test/Build Signals
This file is compile-time constant data. Internal structure provides the best signal: a coherent global block at `0xEC9000`, a CQ cluster at `0xEC90B0`, a CP cluster at `0xEC9120`, and the expected CQ buffer debug registers at the end.
