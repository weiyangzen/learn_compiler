# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c

## Purpose
This file implements MQD manager operations for GFX9 devices, including specialized multi-XCC paths for GFX 9.4.3, 9.4.4, and 9.5.0. It covers CP, HIQ, DIQ, and SDMA MQDs, CWSR control-stack placement, VRAM/GTT MQD allocation choices, checkpoint/restore, wave-state extraction, CU-mask updates, and SDMA queue programming.

## Important APIs/Data Structures
The exported initializer is `mqd_manager_init_v9`. Key functions include `mqd_stride_v9`, `allocate_mqd`, `init_mqd`, `update_mqd`, `get_wave_state`, `get_checkpoint_info`, checkpoint/restore helpers, HIQ helpers, SDMA helpers, and the v9.4.3 multi-XCC variants `init_mqd_v9_4_3`, `update_mqd_v9_4_3`, `load_mqd_v9_4_3`, `destroy_mqd_v9_4_3`, `restore_mqd_v9_4_3`, and `get_wave_state_v9_4_3`. Data structures are `struct v9_mqd` and `struct v9_sdma_mqd`.

## Control Flow
For CWSR compute queues, allocation reserves an enlarged buffer containing the MQD followed by control stack storage, multiplied by XCC count where needed. On selected IP versions, MQDs may live in VRAM unless the APU prefers GTT. Base init programs static CU masks, persistent state, PQ defaults, MQD base, quantum, debugger dispatch pointer setup, AQL, trap-present, and CWSR fields, then updates queue-specific fields. Update programs PQ/RPTR/WPTR/doorbell/IB/EOP/VMID/AQL controls, optional GWS resource limits, CU masks, priority, and active state. Wave-state extraction copies a header and, on v9, copies the control stack from the page after the MQD. Multi-XCC paths initialize/update/load/destroy/checkpoint/restore each XCC MQD and maintain logical XCC IDs.

## Dependencies
The file depends on v9 structures, GC 9 and SDMA 4 masks, generic MQD helpers, DQM state, amdgpu kernel memory allocation/free, IP version checks, SR-IOV mode checks, HDP flush, uaccess, and KFD-to-KGD HQD callbacks.

## Integration Points
DQM selects this manager for GFX9 queue types. CWSR/debugger and CRIU paths use wave-state and checkpoint hooks. GFX9.4.x multi-XCC devices integrate with DQM `current_logical_xcc_start` and `xcc_mask`. SDMA queues use generic SDMA hardware callbacks with v9-specific MQD fields.

## Risks
CWSR control stack must be page-aligned immediately after the MQD; stride mistakes break wave-state and checkpoint paths. VRAM-resident MQDs require HDP flushes after updates/restores. Multi-XCC restore divides control-stack size by XCC count and assumes checkpoint data layout matches. Queue-size and EOP calculations assume valid sizes. Preemption failure checks clear `queue_doorbell_id0`, so diagnostics are one-shot.

## Test/Build Signals
Runtime coverage should include standard GFX9 and GFX9.4.x multi-XCC queue lifecycles, CWSR wave-state copyout, checkpoint/restore with control stacks, VRAM and GTT MQD allocation paths, SR-IOV doorbell mode, SDMA context-switch-in-IB programming, and HDP flush behavior on VRAM MQDs.
