# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v12.c

## Purpose
This file implements MQD manager operations for GFX12.0 devices. It programs v12 compute and SDMA descriptors, exposes wave-state metadata using the newer MQD user context save header, and initializes managers for CP, HIQ, DIQ, and SDMA queue types.

## Important APIs/Data Structures
The exported initializer is `mqd_manager_init_v12`. Key operations are `allocate_mqd`, `init_mqd`, `load_mqd`, `update_mqd`, `get_wave_state`, `init_mqd_hiq`, `init_mqd_sdma`, and `update_mqd_sdma`. Data structures are `struct v12_compute_mqd`, `struct v12_sdma_mqd`, and `struct mqd_user_context_save_area_header`.

## Control Flow
Compute MQDs are allocated at aligned size, zeroed, initialized with header, CU masks, persistent state, PQ defaults, base address, quantum, debugger status bit, atomics support bit, AQL control, and CWSR fields. Update programs queue size, PQ base, rptr/wptr poll addresses, doorbell, IB and EOP controls, VMID, AQL no-update-rptr/slot-based/full behavior, CWSR control, CU masks, priority, and active state. Wave-state query computes control-stack and wave-state sizes from MQD offsets and copies a compact header to userspace. HIQ init adds privileged/KMD queue bits. SDMA update enables MCU WPTR polling, programs scheduling quantum, dummy register, and `SWITCH_INSIDE_IB` to allow context switching inside long command buffers.

## Dependencies
The file depends on v12 structures, GC 12.0 masks, generic MQD helpers, uaccess, amdgpu atomics support checks, and `amdgpu_sdma_phase_quantum`.

## Integration Points
DQM selects these managers for GFX12.0 queues. CP/HIQ/DIQ queues use generic CP load/destroy/free wrappers, while SDMA uses generic SDMA load/destroy/is-occupied wrappers with v12-specific MQD fields. Debugger wave-state paths consume `get_wave_state`.

## Risks
Unlike v10/v11, this file does not provide checkpoint/restore hooks in the initializer, so callers must tolerate absent checkpoint support for this generation or add hooks before enabling CRIU-style flows. Queue-size and EOP size programming still assume valid power-of-two sizes. Header format for wave-state differs from older generations. SDMA allocation uses generic aligned MQD allocation rather than shared SDMA MQD memory.

## Test/Build Signals
Build coverage requires GFX12 masks and v12 structures. Runtime signals include CP/HIQ/SDMA queue creation, AQL progress, SDMA context switching inside long IBs, debugger wave-state header correctness, atomics support bit behavior, and graceful behavior in paths that expect checkpoint hooks.
