# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_qm_regs.h

## Purpose
Defines the main queue-manager register block for TPC0. The 500-plus address map covers global configuration and error state, producer queues, completion queues, command-processor messaging, fence state, arbitration tables, and performance counters.

## Important APIs/Data Structures
The API is the `mmDCORE0_TPC0_QM_*` namespace. Major substructures include PQ descriptors for four producer queues, CQ descriptors for five completion queues, CP state and message arrays, global error or status registers, and large repeated arbitration tables such as `ARB_MST_AVAIL_CRED_*` and `ARB_MST_CHOICE_PUSH_OFST_*`. The header exports 517 address macros over the range `0x400A000`-`0x400AD70`; representative entries are `mmDCORE0_TPC0_QM_GLBL_CFG0`, `mmDCORE0_TPC0_QM_GLBL_CFG1`, `mmDCORE0_TPC0_QM_GLBL_CFG2`, `mmDCORE0_TPC0_QM_GLBL_ERR_CFG`, `mmDCORE0_TPC0_QM_GLBL_ERR_CFG1`, `mmDCORE0_TPC0_QM_GLBL_ERR_ARC_HALT_EN`.

## Control Flow
The register layout suggests a queue-manager lifecycle of configuring global behavior, provisioning PQ and CQ ring addresses and sizes, arming command-processor or fence state, tuning arbitration, and then monitoring status or performance counters during execution.

## Dependencies
Depends on MMIO helpers, queue-manager firmware or micro-architectural expectations, and any field-definition headers used to decode the packed words in this map.

## Integration Points
Integrates as the core scheduling and submission surface for TPC0 work. Higher-level command submission code almost certainly serializes queue state into this bank.

## Risks
This block is dense and stateful. Ring-base mistakes, queue-index confusion, or mismatched arbitration settings can create deadlocks or starvation that are hard to attribute back to a single register write.

## Test/Build Signals
Build signal is straightforward inclusion. Better validation comes from queue activity, healthy status transitions, and sensible performance counters after representative queues are provisioned.
