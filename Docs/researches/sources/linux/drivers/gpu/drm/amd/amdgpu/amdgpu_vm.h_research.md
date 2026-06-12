# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_vm.h

## Purpose
`amdgpu_vm.h` defines the public GPUVM contract for AMDGPU. It declares PTE/PDE flag encodings, VM address-space constants, VMHUB layout, page-table level enums, VM data structures, update backend interfaces, and the function prototypes used by mapping, submission, fault, and page-table code.

## Important APIs/Data Structures
- PTE/PDE macros define validity, system/snooped, TMZ, executable/read/write, fragment, PRT, no-retry, MTYPE, GFX12 DCC/bus atomics, and ASIC-dependent PDE/PTE flag variants.
- `enum amdgpu_vm_level` models the hierarchy from `AMDGPU_VM_PDB3` through `AMDGPU_VM_PTB`.
- `struct amdgpu_vm_bo_base` tracks one BO's relationship to a VM and state-machine list membership.
- `struct amdgpu_vm_pte_funcs` abstracts ASIC packet emitters for copy/write/set PTE operations.
- `struct amdgpu_vm_update_params` and `struct amdgpu_vm_update_funcs` abstract CPU and SDMA VM update implementations.
- `struct amdgpu_vm` stores the VA interval tree, eviction/status locks, BO state lists, root PD, scheduler entities, TLB fences/sequences, PASID, reserved VMIDs, backend selection, fault FIFO, KFD process info, task info, LRU bulk move, compute/TLB flags, memory partition id, and cached fault info.
- `struct amdgpu_vm_manager` stores VMID managers, address-space sizing, page-table format parameters, PTE scheduler hooks, PRT state, update mode, PASID xarray, and global fault cache.

## Control Flow
The header itself contains no high-level runtime flow, but its inline helpers participate in critical control paths. `amdgpu_vm_tlb_seq()` synchronizes with the last TLB flush fence's spinlock before reading the sequence. `amdgpu_vm_eviction_lock`, `amdgpu_vm_eviction_trylock`, and `amdgpu_vm_eviction_unlock` wrap the VM eviction mutex with `memalloc_noreclaim` protection because MMU notifiers may run in reclaim context.

## Dependencies
The header depends on Linux xarray/IDR/KFIFO/rbtree/sched-mm, DRM scheduler/file/TTM BO types, and AMDGPU sync/ring/ID/TTM declarations. Many macros depend on `amdgpu_ip_version()` and GMC hardware version semantics.

## Integration Points
This is consumed by `amdgpu_vm.c`, `amdgpu_vm_pt.c`, CPU and SDMA update backends, TLB fence code, command submission, KFD, VMID management, GMC programming, debugfs, and BO move/eviction paths. The `amdgpu_vm_update_funcs` table is the formal seam between generic VM range walking and backend-specific table writes.

## Risks
Flag definitions are ASIC-version-sensitive; incorrect use can create invalid mappings, wrong cache behavior, or broken no-retry/PRT handling. The `amdgpu_vm` list state model is broad, so new callers must preserve lock and reservation rules. `amdgpu_vm_get_task_info_vm()` assumes `vm->task_info` exists when `vm` is non-NULL. TLB sequence reads deliberately synchronize with fence lifetime, so changing fence ownership can create races.

## Test/Build Signals
Compile-time signals include all users agreeing on struct layout, flag names, and prototypes. Runtime signals include VM update backend selection, correct TLB sequence increments, eviction lock behavior under MMU notifier pressure, PASID fault lookup, BO state transitions, and successful page table creation across ASIC generations including GFX12 flag paths.
