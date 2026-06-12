# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_regs.h

## Purpose
This header is the main register map for the MME queue manager. It covers global configuration and error state, producer and completion queues, arbitration and bandwidth controls, indirect gateways, and performance counters.

## Important APIs/Data Structures
The file exports 517 addresses from 0x40CA000 through 0x40CAD70. Early groups cover global config/status/error registers; large middle sections define per-queue base/size/PI/CI/config/status windows for PQ/CQ and related scheduler machinery; later entries add indirect APB gateway registers and performance counters such as `PERF_CNT_FREE_*`, `PERF_CNT_IDLE_*`, and `PERF_CNT_CFG`.

## Control Flow
This address map drives the queue manager’s full control flow: establish queue memory, publish producer indices, observe consumer/completion indices and error state, manage arbitration, and optionally use indirect or perf registers for diagnostics.

## Dependencies
The header is standalone in C terms. In practice it depends on the ARC, CGM, and AXUSER side blocks because those extend how this QM instance boots firmware, annotates memory traffic, and handles congestion.

## Integration Points
It is the hub for the listed QM headers: `dcore0_mme_qm_arc_aux_regs.h`, `dcore0_mme_qm_arc_acp_eng_regs.h`, `dcore0_mme_qm_arc_dup_eng_regs.h`, `dcore0_mme_qm_arc_dup_eng_axuser_regs.h`, `dcore0_mme_qm_axuser_secured_regs.h`, `dcore0_mme_qm_axuser_nonsecured_regs.h`, and `dcore0_mme_qm_cgm_regs.h`.

## Risks
This is a broad and stateful block, so address/version skew would be catastrophic. Queue programming bugs can also corrupt producer/consumer flow without obvious immediate crashes, making CI/PI mismanagement and incorrect queue sizing significant risks.

## Test/Build Signals
Strong signals include queue bring-up, index advancement, interrupt/error handling, and performance counter movement under workload. Compile-time validation alone is weak because the file has no executable logic.

