# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v5_2.c

## Purpose

`sdma_v5_2.c` implements AMDGPU SDMA 5.2 support for GC 10.3-era devices. It provides firmware declarations, register offset handling for up to four SDMA instances, packet emission, VM PTE update helpers, ring lifecycle, direct firmware loading, queue reset/preemption, interrupt handling, clock/light-sleep management, IP state dump support, and the exported `sdma_v5_2_ip_block`.

Compared with SDMA 5.0, this file broadens instance support, uses GC 10.3 register definitions, has firmware-version gates for clock-gating features, includes GFXOFF begin/end hooks for ring use, and raises copy/fill limits to `1 << 30`.

## Important APIs/Data Structures

- `sdma_v5_2_ip_block`: exported `amdgpu_ip_block_version` with type `AMD_IP_BLOCK_TYPE_SDMA`, version `5.2.0`, and `sdma_v5_2_ip_funcs`.
- `sdma_v5_2_ip_funcs`: AMD IP lifecycle table for init/fini, suspend/resume, idle/wait, soft reset, clock/power gating, and IP dump/print.
- `sdma_v5_2_ring_funcs`: SDMA ring operations, including begin/end use hooks that control GFXOFF, preemption, queue reset, VM flush, register waits, tests, and packet emission.
- `sdma_v5_2_buffer_funcs`: copy/fill callbacks with `1 << 30` byte maxima.
- `sdma_v5_2_vm_pte_funcs`: SDMA-backed VM PTE copy/write/set callbacks.
- `sdma_v5_2_sdma_funcs`: kernel queue stop/start/soft-reset hooks.
- `sdma_reg_list_5_2`: register list used for SDMA IP state dumps.
- `sdma_v5_2_seq_to_irq_id()` and `sdma_v5_2_seq_to_trap_id()`: map SDMA instance sequence numbers to IH client IDs and trap source IDs for up to four instances.
- MQD setup uses `struct v10_sdma_mqd`, matching the SDMA 5.x queue descriptor shape.

## Control Flow

Early init loads shared SDMA microcode through `amdgpu_sdma_init_microcode(adev, 0, true)`, then registers ring, buffer, VM PTE, IRQ, and MQD functions. Software init registers one trap IRQ per configured instance, initializes each ring, assigns doorbells from `adev->doorbell_index.sdma_engine[i]`, allocates IP dump storage, sets supported reset flags, and initializes SDMA reset-mask sysfs state.

Hardware init calls `sdma_v5_2_start()`. SR-IOV VFs skip firmware loading and use a reduced path that disables context switching/engines before resuming ring registers. Bare-metal direct-load paths call `sdma_v5_2_load_microcode()`, optionally wait in emulation, then perform a soft reset through the SDMA IP block, unhalt engines, enable context switching, and resume rings.

Per-ring resume configures ring-buffer size, read/write pointers, write-pointer polling address/control, read-pointer writeback, ring base, minor pointer update sequencing, doorbell enable/offset and range, UTC L1/cache policy including `LLC_NOALLOC`, F32 unhalt, ring-buffer enable, and IB enable. It then runs `amdgpu_ring_test_helper()`.

Interrupt handling routes traps from SDMA0, SDMA1, SDMA2, and SDMA3 Sienna Cichlid client IDs to `amdgpu_fence_process()` for ring 0 of the corresponding instance. Compute and page queues are acknowledged only as placeholders.

Queue reset flow mirrors SDMA 5.0: helper begin/end around KFD suspend/resume and `amdgpu_sdma_reset_engine()`. Stop/restore enter GFX RLC safe mode, freeze/unfreeze the engine, halt F32, disable UTC L1, and resume the instance. IB preemption emits a trailing fence, writes `mmSDMA0_GFX_PREEMPT` for the instance, polls the fence, then deasserts preemption.

Clock-gating flow checks firmware-version support before enabling MGCG or light sleep. Ring begin/end hooks explicitly disallow and allow GFXOFF around SDMA activity, and `sdma_v5_2_ring_set_wptr()` uses direct WPTR writes on SDMA IP version `5.2.1` to compensate for missed doorbells during power-gating.

## Dependencies

The file depends on AMDGPU core headers, firmware helpers, trace definitions, SDMA common helpers, SOC15 accessors, GC 10.3 register offsets/masks, SDMA0-3 interrupt source headers, Navi10 SDMA packet macros, and NBIO v2.3 helpers. It uses common AMDGPU subsystems for ring initialization, fences, IB scheduling, writeback allocation, VM TLB flush, KFD suspend/resume, reset masks, GFXOFF control, and doorbell programming.

Firmware dependencies are declared for Sienna Cichlid, Navy Flounder, Dimgrey Cavefish, Beige Goby, Van Gogh, Yellow Carp, `sdma_5_2_6`, and `sdma_5_2_7`.

## Integration Points

The exported IP block integrates SDMA 5.2 with AMDGPU IP discovery/lifecycle. Ring funcs integrate with scheduler submission, fence processing, VM updates, IB preemption, and per-queue reset. Buffer funcs register SDMA copy/fill for memory movement if no earlier buffer funcs are installed. IRQ funcs attach the SDMA trap source to the common IRQ subsystem. MQD funcs expose DMA queue setup for users of `AMDGPU_HW_IP_DMA`. Reset-mask sysfs hooks expose reset capabilities. GFXOFF hooks coordinate SDMA activity with GPU power-management behavior.

## Risks

- The register offset function has special handling for instances 0/1 versus 2/3; incorrect `adev->sdma.num_instances` or reg-offset tables can route MMIO to the wrong base.
- `sdma_v5_2_wait_for_idle()` reads four instances unconditionally, even though initialization loops use `adev->sdma.num_instances`.
- Firmware-version gates mutate `adev->cg_flags` when support is absent, so one unsupported instance can disable a global advertised capability.
- Doorbell reliability workarounds for IP version `5.2.1` rely on begin/end-use GFXOFF bracketing. Removing or bypassing those hooks risks missed SDMA wakeups.
- RLC/compute queue stop/resume paths remain placeholders.
- Direct firmware load requires firmware on `adev->sdma.instance[i].fw`; missing firmware returns `-EINVAL`.
- Trap handling processes only ring 0 fences; compute/page rings remain TODO comments.

## Test/Build Signals

Build signals include successful resolution of GC 10.3 register macros, SDMA0-3 IRQ source IDs, Navi10 packet macros, `struct v10_sdma_mqd`, and `sdma_v5_2_ip_block`. Runtime self-tests are `sdma_v5_2_ring_test_ring()` and `sdma_v5_2_ring_test_ib()`, which validate SDMA writes and IB fence completion using `0xDEADBEEF`. Hardware init validates each resumed ring via `amdgpu_ring_test_helper()`. IP dump/print functions provide diagnostic register snapshots from `sdma_reg_list_5_2`. Firmware-version-dependent logs and failures from `amdgpu_sdma_init_microcode()`/direct load are important bring-up signals.
