# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_qm_regs.h

## Purpose
This file is the MMIO address map for the `TPC0_QM` queue-manager instance. It gives the concrete offsets used to configure and observe TPC0’s producer queue, completion queue, command-processor side channel, and queue-buffer debug access.

## Important APIs/Data Structures
The block starts at `mmTPC0_QM_GLBL_CFG0` (`0xE08000`) and is organized into a global register cluster, a `PQ_*` producer-queue cluster, a `CQ_*` completion-queue cluster, and a CP/debug tail. Notable families are `PQ_BASE_*`, `PQ_SIZE`, `PQ_PI`, `PQ_CI`, `PQ_PUSH0`-`PQ_PUSH3`, `PQ_STS*`, `CQ_PTR_*`, `CQ_TSIZE`, `CQ_CTL`, `CQ_STS*`, `CP_MSG_BASE*`, `CP_LDMA_*`, `CP_FENCE*`, `CP_STS`, `CP_CURRENT_INST_*`, and the `PQ_BUF_*`/`CQ_BUF_*` inspection registers.

## Control Flow
The register ordering makes the intended use straightforward. Driver code first reaches the global configuration region, then sets up producer queue geometry, pushes descriptors into the PQ push registers, configures completion queue observation, and later inspects CP or buffer-debug registers if execution stalls or misbehaves. The address map thus mirrors the lifecycle of queue submission and completion tracking.

## Dependencies
The addresses depend on the field definitions in `tpc0_qm_masks.h` to be useful. They also depend on surrounding driver code choosing the QMAN path rather than the neighboring `CMDQ` path, because both blocks contain similarly named global, CQ, CP, and debug registers but serve different submission models.

## Integration Points
These macros are consumed by low-level queue submission code, completion polling paths, CP synchronization helpers, and debug routines that need raw queue-buffer visibility. They sit on the boundary between host-side scheduler logic and the TPC0 hardware execution pipeline.

## Risks
The largest risk is block confusion: `TPC0_QM` and `TPC0_CMDQ` are both queue-related and have parallel address families with different base ranges. Inside the QMAN block, the dense grouping of queue and CP registers makes off-by-one or wrong-family accesses easy if consumers hardcode arithmetic instead of using the specific macros.

## Test/Build Signals
This header is compile-time data, so successful inclusion is the direct build signal. Internally, the address map is consistent: global control at `0xE08000`, PQ around `0xE08060`, CQ around `0xE080B0`, CP around `0xE08120`, and debug buffer windows near `0xE08300`.
