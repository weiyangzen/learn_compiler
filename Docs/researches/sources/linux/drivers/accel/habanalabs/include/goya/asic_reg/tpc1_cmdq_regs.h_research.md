# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc1_cmdq_regs.h

## Purpose
This header provides the MMIO offsets for the `TPC1_CMDQ` command-queue block. It is the instance-1 address map for command submission support around a TPC, including global control, completion queue management, command-processor messaging, LDMA offsets, fence bookkeeping, and queue-buffer inspection.

## Important APIs/Data Structures
The map begins at `mmTPC1_CMDQ_GLBL_CFG0` (`0xE49000`) and follows the same structure as the TPC0 command queue instance. The important groups are `GLBL_*` for enable/protection/error/status, `CQ_*` for completion queue pointers, size, control, rate limiting, and FIFO occupancy, `CP_MSG_BASE*` and `CP_LDMA_*` for message/LDMA setup, `CP_FENCE*` and `CP_STS` for synchronization state, `CP_CURRENT_INST_*` and `CP_DBG_0` for observability, and `CQ_BUF_ADDR`/`CQ_BUF_RDATA` for direct queue-buffer reads.

## Control Flow
The file exposes no logic, but the address families define the expected operational sequence. Software reaches the global registers first, then programs the completion queue, then configures the command-processor side channel, and finally uses the tail registers for status readback or raw buffer inspection. All bit semantics are implied rather than encoded here, so callers are expected to pair these offsets with the corresponding mask definitions used for the command-queue prototype.

## Dependencies
This header depends on external field definitions for the CMDQ prototype and on the wider driver’s MMIO helpers. It is also instance-specific: consumers must deliberately choose `TPC1_CMDQ` rather than the equivalent TPC0, TPC2, or TPC3 block.

## Integration Points
The addresses integrate with per-TPC work completion handling, command-processor messaging, local DMA sequencing, and synchronization/fence management for the TPC1 execution path. Any code that builds or drains a completion queue for TPC1 needs this file’s offsets.

## Risks
The biggest risks are cross-instance confusion and assuming this block is interchangeable with `TPC1_QM`. The address families are similar enough that using the wrong base can silently target a different hardware block. Within the block, the repeated queue and fence registers are susceptible to indexing or copy-paste mistakes.

## Test/Build Signals
This is compile-time data only. The local structural signal is strong: the base range is coherent, the CQ cluster starts near `0xE490B0`, the CP cluster near `0xE49120`, and the map terminates with the expected CQ buffer debug window.
