# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_queue.c

## Purpose
This file implements generic KFD queue object allocation, queue buffer validation/reference management, optional SVM-backed CWSR buffer pinning, BO-VA queue reference release, and per-topology CWSR/EOP/debug memory size calculation.

## Important APIs/Data Structures
- `init_queue()` allocates a `struct queue` and copies initial `queue_properties`; `uninit_queue()` frees it.
- `print_queue_properties()` and `print_queue()` emit debug metadata.
- `kfd_queue_buffer_get()` validates that a user GPU address maps exactly to an AMDGPU VM BO mapping and increments both the BO refcount and BO-VA queue refcount.
- `kfd_queue_acquire_buffers()` acquires write pointer, read pointer, ring, optional EOP, and CWSR buffers for a queue.
- `kfd_queue_release_buffers()`, `kfd_queue_unref_bo_va()`, and `kfd_queue_unref_bo_vas()` release BO and BO-VA queue references.
- `kfd_queue_ctx_save_restore_size()` computes topology properties for control stack, context save/restore, debugger memory, and EOP buffer size.

## Control Flow
Queue creation calls `kfd_queue_acquire_buffers()` before or during PQM/DQM setup. The function finds the topology device, computes expected ring size, reserves the VM root BO, validates and refs write/read/ring mappings, then for compute queues validates optional EOP, exact control-stack size, sufficient CWSR area, and CWSR buffer mapping. If the CWSR GPUVM BO lookup fails, it drops the VM reservation and tries `kfd_queue_buffer_svm_get()` for always-mapped SVM ranges. Failures release any acquired refs.

SVM get walks process SVM ranges under the SVM lock, verifies mappings to the target GPU, checks always-mapped flags, and increments queue refcounts. SVM put decrements queue refcounts for overlapping ranges and child ranges. Release always unrefs standard BO pointers and calls SVM put for the CWSR address range.

Context sizing computes per-CU SGPR/VGPR/LDS/HWREG sizes by GFX target version, derives wave counts, aligns workgroup data and control stack, applies GFX10 control-stack clamping, then stores `ctl_stack_size`, `debug_memory_size`, `cwsr_size`, and `eop_buffer_size` in topology node properties.

## Dependencies
The file depends on `kfd_priv.h`, topology lookup, optional `kfd_svm.h`, AMDGPU VM/BO APIs, and topology node properties. It uses `CONFIG_HSA_AMD_SVM` to compile real SVM queue-buffer handling or stubs returning `-EINVAL`.

## Integration Points
PQM calls queue init/uninit and buffer acquire/release during queue create/destroy/update. DQM and MQD managers consume validated `queue_properties` addresses and BO references. Topology initialization calls `kfd_queue_ctx_save_restore_size()` so user-mode queue creation can validate expected CWSR and EOP sizes. SVM code uses `queue_refcount` to prevent invalidation of ranges backing active queue state.

## Risks
The exact-address and exact-size checks in `kfd_queue_buffer_get()` are strict; user mappings that are larger, smaller, or offset fail. Error unwinding must keep BO refs and BO-VA queue refs balanced. CWSR release calls SVM put even if the CWSR BO path succeeded, relying on SVM put being harmless for non-SVM ranges. Context size formulas are hardware-specific and must be updated for new GFX versions. Queue buffer SVM handling requires always-mapped ranges; missing flags cause queue creation failure. VM root BO reservation order is important for avoiding deadlocks.

## Test/Build Signals
Build signals include configurations with and without `CONFIG_HSA_AMD_SVM`. Runtime signals include successful queue creation with GPUVM-backed buffers, failure for unmapped or wrong-sized ring/read/write pointer mappings, compute queue validation of EOP and CWSR sizes, SVM-backed CWSR queue creation, balanced BO-VA queue_refcount after destroy, and topology-reported CWSR/EOP sizes across GFX8, GFX9, GFX10, GFX11, and GFX12 targets.
