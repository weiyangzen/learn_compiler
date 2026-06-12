# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/cik_sdma.c

## Purpose
`cik_sdma.c` implements the CIK SDMA IP block. It loads SDMA firmware, initializes two SDMA instances and their gfx rings, emits SDMA packets for IBs, fences, VM updates, buffer copy/fill, and cache/TLB synchronization, handles SDMA interrupts, and provides lifecycle hooks for the AMDGPU IP framework.

## Important APIs/data structures
The exported object is `cik_sdma_ip_block`. Important callback tables are `cik_sdma_ip_funcs`, `cik_sdma_ring_funcs`, `cik_sdma_trap_irq_funcs`, `cik_sdma_illegal_inst_irq_funcs`, `cik_sdma_vm_pte_funcs`, and `cik_sdma_buffer_funcs`. Key state includes `adev->sdma.num_instances`, `adev->sdma.instance[i].ring`, firmware headers, `sdma_offsets`, `struct amdgpu_ring`, `struct amdgpu_ib`, `struct amdgpu_irq_src`, and writeback memory.

## Control flow
Early init sets two SDMA instances, requests chip-specific `amdgpu/<chip>_sdma.bin` and `sdma1.bin` firmware, installs ring/IRQ/buffer callbacks, and registers VM PTE functions. Software init registers SDMA trap and illegal-instruction interrupt IDs and initializes each ring. Hardware init loads firmware after halting engines, enables context switching, programs ring buffers, writeback addresses, tiling config, IB control, and then runs ring tests. Ring submission emits aligned indirect-buffer packets, fences write sequence values and then trap, pipeline sync polls fence memory, VM flush emits GMC TLB writes plus invalidate polling, and HDP flush polls request/done registers. Interrupt processing maps ring IDs to SDMA instances and processes fences for gfx queues; illegal instruction IRQs fault the corresponding scheduler.

## Dependencies
The file depends on firmware loading, AMDGPU ucode helpers, trace support, `cikd.h` SDMA packet macros, `cik.h` for SRBM selection and TLB write count, and CIK BIF/GCA/GMC/OSS register headers. It also uses AMDGPU ring, IB, fence, VM, IRQ, scheduler, and memory-manager buffer APIs.

## Integration points
`cik.c` registers this block for all supported CIK ASICs. The memory manager uses `cik_sdma_buffer_funcs` and SDMA0 as the copy/fill ring. The VM subsystem uses `cik_sdma_vm_pte_funcs` for page table updates. The fence system relies on SDMA trap interrupts, and the ring scheduler uses the ring functions for command submission. Clock-gating integration toggles SDMA MGCG and memory light-sleep bits from IP power-management calls.

## Risks
Firmware is mandatory; missing per-chip SDMA blobs fail early init. Compute RLC SDMA queues are marked `XXX todo`, so only gfx rings are fully initialized/handled. Ring pointers are converted between dwords and byte-addressed hardware registers, and IBs require 8-dword alignment. Illegal-instruction processing trusts `instance_id` from the interrupt ring ID and indexes SDMA instances directly. Clock-gating code programs both SDMA register offsets even if instance assumptions change. Firmware feature version controls burst NOP encoding.

## Test/build signals
Build signals include `MODULE_FIRMWARE` paths, SDMA packet macro availability, and linkage of all AMDGPU ring/IRQ/VM APIs. Runtime tests are built in: `amdgpu_ring_test_helper` calls `cik_sdma_ring_test_ring`, and `cik_sdma_ring_test_ib` writes `0xDEADBEEF` through an IB and waits on a fence. Additional signals include firmware header prints, firmware-load error logs, `SRBM_SOFT_RESET` logs, `-ETIMEDOUT` from idle/ring tests, SDMA trap debug logs, and scheduler faults for illegal instructions.
