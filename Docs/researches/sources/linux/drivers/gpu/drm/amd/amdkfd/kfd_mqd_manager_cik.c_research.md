# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_cik.c

## Purpose
This file implements MQD manager operations for CIK-era KFD devices. It supports CP, HIQ, DIQ, and SDMA queue descriptors using CIK MQD/register layouts and maps the generic MQD manager abstraction onto CIK hardware fields.

## Important APIs/Data Structures
The exported initializer is `mqd_manager_init_cik`. Important internal functions include `init_mqd`, `update_mqd`, `update_mqd_hiq`, `load_mqd`, `init_mqd_sdma`, `update_mqd_sdma`, checkpoint/restore helpers for CP and SDMA, and debugfs dump helpers. Data structures are `struct cik_mqd` and `struct cik_sdma_rlc_registers`.

## Control Flow
CP MQD allocation uses KFD GTT sub-allocation. `init_mqd` zeroes the descriptor, sets header, pipeline stat, CU masks, persistent state, MQD base, quantum, priority, and AQL enablement, then delegates to `update_mqd`. Generic update programs PQ control/base/read-pointer/doorbell/VMID fields, applies ATC flags where requested, handles AQL no-update-rptr behavior, updates CU masks, and records queue active state. HIQ update sets privileged/KMD queue bits. SDMA update programs ring size, VMID, read-pointer writeback, base addresses, doorbell offset, virtual address, and engine/queue IDs. The initializer selects function pointers per MQD type.

## Dependencies
The file depends on CIK register and structure headers, OSS masks, generic MQD helpers, KFD private queue types, and KFD-to-KGD HQD callbacks for load/destroy/is-occupied.

## Integration Points
DQM calls `mqd_manager_init_cik` for CIK queue types. Kernel queues use the HIQ path. User CP queues use CP operations. SDMA queues use the SDMA-specific MQD register block and generic SDMA hardware callbacks. Debugfs can dump raw descriptors when enabled.

## Risks
CIK uses older PQ, ATC, and SDMA register layouts; reusing newer bit shifts would misprogram queues. CU masks are limited to four SEs here. AQL write pointer shift and queue-size calculations must match hardware expectations. Restore paths must update doorbell offsets after copying checkpointed MQD data or restored queues will ring stale doorbells.

## Test/Build Signals
Build signals include CIK structure/register definitions and debugfs conditionals. Runtime validation should cover CP/HIQ/DIQ/SDMA queue creation, AQL and PM4 queue formats, checkpoint/restore with doorbell rebasing, CU-mask updates, and debugfs MQD dumps on CIK-supported devices.
