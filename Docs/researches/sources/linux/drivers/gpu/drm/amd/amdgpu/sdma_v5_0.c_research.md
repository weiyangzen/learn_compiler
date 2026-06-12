# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v5_0.c

## Purpose

`sdma_v5_0.c` implements the AMDGPU SDMA 5.0 IP block for Navi10-generation GC 10.1 hardware. It owns SDMA firmware declaration/loading, register offset translation for SDMA instances, ring command emission, VM page-table update packets, ring bring-up/tear-down, IRQ handling, queue reset/preemption, clock-gating controls, IP state dump support, and the exported `sdma_v5_0_ip_block`.

The file targets two SDMA instances and uses Navi10 packet definitions. It supports direct firmware loading for emulation/direct-load paths, while comments note real Navi10 parts normally use PSP loading.

## Important APIs/Data Structures

- `sdma_v5_0_ip_block`: exported `amdgpu_ip_block_version` with type `AMD_IP_BLOCK_TYPE_SDMA`, version `5.0.0`, and `sdma_v5_0_ip_funcs`.
- `sdma_v5_0_ip_funcs`: lifecycle entry points for early/software/hardware init, fini, suspend/resume, idle checks, soft reset, clock/power gating, and IP state dump/print.
- `sdma_v5_0_ring_funcs`: SDMA ring contract for read/write pointers, IB emission, fences, VM flush, HDP flush, tests, NOP insertion, IB padding, register waits/writes, conditional execution, preemption, and queue reset.
- `sdma_v5_0_buffer_funcs`: buffer copy/fill callbacks for the memory manager, with `0x400000` byte copy/fill limits.
- `sdma_v5_0_vm_pte_funcs`: VM PTE update callbacks for copy, write, and set-PTE/PDE packet generation.
- `sdma_v5_0_sdma_funcs`: per-kernel-queue operations for stop, restart, and soft-reset engine.
- `sdma_reg_list_5_0`: register dump list used by `dump_ip_state`/`print_ip_state`.
- Golden register tables: common SDMA 5 settings, SR-IOV-specific settings, and Navi10/Navi14/Navi12/Cyan Skillfish deltas.
- MQD support uses `struct v10_sdma_mqd` and installs `adev->mqds[AMDGPU_HW_IP_DMA].init_mqd`.

## Control Flow

Early init calls `sdma_v5_0_init_microcode()` for every configured SDMA instance, then installs ring, buffer, VM PTE, IRQ, and MQD function tables. Software init registers SDMA0 and SDMA1 trap IRQ IDs, initializes each `adev->sdma.instance[i].ring`, assigns doorbells from `adev->doorbell_index.sdma_engine[]`, allocates the IP dump buffer, and initializes the SDMA reset mask sysfs state.

Hardware init first programs golden registers according to `amdgpu_ip_version(adev, SDMA0_HWIP, 0)`, then calls `sdma_v5_0_start()`. Start has a special SR-IOV VF path that disables context switching/engines and resumes the rings without direct firmware loading. Bare-metal direct-load paths call `sdma_v5_0_load_microcode()`, unhalt engines, enable context switching/preemption, resume GFX rings, and leave RLC resume as a no-op.

Ring resume programs queue0/GFX ring-buffer size, read/write pointers, shadow write-pointer polling, read-pointer writeback, base addresses, doorbell enable/offset, NBIO doorbell range, UTC L1/cache policy, MCBP, and IB enable. Resume optionally restores `ring->wptr`/`rptr` when recovering a queue.

Command emission functions serialize SDMA packets into either rings or IBs: indirect buffers, GCR memory sync, HDP flush, fences/traps, VM PTE copy/write/set, pipeline sync, VM flush delegation, SRBM writes, register waits, linear copy, and constant fill.

Reset/preemption flow uses `sdma_v5_0_reset_queue()` to bracket ring reset helper state, suspend/resume KFD, call `amdgpu_sdma_reset_engine()`, and finish ring recovery. `sdma_v5_0_stop_queue()` enters RLC safe mode, disables the queue, freezes it, waits for `FROZEN` or idle status, halts F32, disables UTC L1, then exits safe mode. `sdma_v5_0_restore_queue()` unfreezes and resumes the instance. `sdma_v5_0_ring_preempt_ib()` emits a trailing fence, asserts `GFX_PREEMPT`, polls the trailing fence, and deasserts preemption.

## Dependencies

The file depends on AMDGPU core structures and helpers from `amdgpu.h`, firmware helpers from `amdgpu_ucode.h`, tracing from `amdgpu_trace.h`, SDMA shared helpers from `sdma_common.h`, SOC15 register access, GC 10.1 register offsets/masks, SDMA0/SDMA1 interrupt source IDs, Navi10 SDMA packet macros, and NBIO v2.3 doorbell/HDP flush helpers.

Runtime dependencies include `adev->sdma`, `adev->nbio.funcs`, `adev->nbio.hdp_flush_reg`, `adev->firmware.load_type`, `adev->doorbell_index`, `adev->mman`, `adev->mqds`, `adev->wb`, `adev->cg_flags`, and global controls such as `amdgpu_sriov_vf()`, `amdgpu_emu_mode`, `amdgpu_sdma_phase_quantum`, and `adev->debug_disable_gpu_ring_reset`.

## Integration Points

The exported IP block plugs into the AMDGPU IP discovery/lifecycle system. Ring funcs connect this SDMA generation to scheduler submission, fence processing, VM flush/PTE updates, and ring reset. Buffer funcs register SDMA as the memory manager's copy/fill engine if no earlier buffer funcs are installed. IRQ funcs route SDMA trap interrupts to `amdgpu_fence_process()` for ring 0 on each SDMA instance. MQD funcs integrate with DMA queue creation using the v10 SDMA MQD layout. Sysfs reset-mask helpers expose supported reset modes.

Firmware integration is declared with `MODULE_FIRMWARE()` entries for Navi10, Navi14, Navi12, and Cyan Skillfish SDMA images. Direct microcode loading parses `sdma_firmware_header_v1_0`; non-direct loading is expected to be handled outside this file.

## Risks

- `sdma_v5_0_enable()` computes `inst_mask = GENMASK(num_instances - 1, 0)` but passes `1 << inst_mask` to `sdma_v5_0_gfx_stop()` when disabling; for two instances this becomes `1 << 3`, which does not match the usual bitmask shape. Any change near this path needs hardware-aware review.
- `sdma_v5_0_wait_for_idle()` reads instances 0 and 1 unconditionally, so it assumes two instances even though many loops use `adev->sdma.num_instances`.
- RLC queues are intentionally unimplemented (`sdma_v5_0_rlc_stop()` TODO and `sdma_v5_0_rlc_resume()` no-op), so behavior only covers GFX/kernel SDMA rings.
- Big-endian paths are noted but several pointer reads/writes still carry `XXX` comments about byte swapping.
- Direct firmware loading requires `adev->sdma.instance[i].fw`; missing firmware returns `-EINVAL`.
- Queue reset/preemption directly manipulates hardware freeze/halt/preempt registers and depends on timeout/idle status semantics.
- Clock-gating state writes are skipped in SR-IOV VFs and are version-gated; adding hardware variants requires matching golden registers and gating behavior.

## Test/Build Signals

Build signals include successful resolution of GC 10.1 register macros, Navi10 packet macros, SDMA IRQ source IDs, `struct v10_sdma_mqd`, and the exported `sdma_v5_0_ip_block` declared by the header. Runtime self-tests are `sdma_v5_0_ring_test_ring()` and `sdma_v5_0_ring_test_ib()`, both writing `0xDEADBEEF` through SDMA and checking writeback/fence completion. Hardware init uses `amdgpu_ring_test_helper()` after each ring resume. Dump/print state uses `sdma_reg_list_5_0` and provides diagnostic signal after hangs. Firmware availability is indicated by the `MODULE_FIRMWARE()` declarations and `amdgpu_sdma_init_microcode()`/`sdma_v5_0_load_microcode()` return values.
