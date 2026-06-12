# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc1_qm_regs.h

## Purpose
This file maps the `TPC1_QM` queue-manager block into MMIO space. It is the instance-1 address catalog for producer-queue submission, completion-queue tracking, command-processor sideband control, and queue-buffer debug access.

## Important APIs/Data Structures
The address families mirror the QMAN prototype used by TPC0. `mmTPC1_QM_GLBL_*` covers global control and error/status registers. `PQ_BASE_*`, `PQ_SIZE`, `PQ_PI`, `PQ_CI`, `PQ_PUSH0`-`PQ_PUSH3`, `PQ_STS*`, and `PQ_RD_RATE_LIM_*` define the producer queue. `CQ_CFG*`, `CQ_PTR_*`, `CQ_TSIZE`, `CQ_CTL`, `CQ_STS*`, and `CQ_RD_RATE_LIM_*` define the completion queue. The tail `CP_MSG_BASE*`, `CP_LDMA_*`, `CP_FENCE*`, `CP_STS`, `CP_CURRENT_INST_*`, and `PQ_BUF_*`/`CQ_BUF_*` registers support synchronization, sideband transfers, and raw queue inspection.

## Control Flow
The register order reflects queue-manager operation: initialize globally, configure PQ backing memory and push descriptors, configure CQ completion tracking, then observe CP and queue status while work is running. The tail debug windows provide a fallback inspection path if logical indices and status bits are not enough to explain behavior.

## Dependencies
The header assumes companion field definitions for the QMAN prototype and depends on external MMIO access helpers. It also relies on the TPC1 configuration and scheduler path to populate the queue contents that this block will consume and retire.

## Integration Points
This block sits directly in the TPC1 work-submission path. It ties together host queue memory, completion handling, command-processor synchronization messages, and low-level debug tools that may need to inspect PQ or CQ contents directly during failure analysis.

## Risks
The main hazard is mixing `TPC1_QM` with `TPC1_CMDQ`, because the register naming is parallel but the semantics differ. Another risk is accidental confusion between PQ and CQ register families when calculating queue ownership or completion state. Since the file is just an address map, none of these mistakes are self-detecting here.

## Test/Build Signals
Successful compilation is the direct build signal. The file also shows a disciplined block layout: global registers at `0xE48000`, PQ at `0xE48060`, CQ at `0xE480B0`, CP at `0xE48120`, and raw buffer views near `0xE48300`.
