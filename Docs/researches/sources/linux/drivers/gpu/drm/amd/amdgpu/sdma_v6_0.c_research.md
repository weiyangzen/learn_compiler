# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v6_0.c

## Purpose

`sdma_v6_0.c` implements AMDGPU SDMA 6.0/6.1 support for GC 11-era hardware. It defines firmware names, register offset mapping, queue0 packet emission, ring lifecycle, broadcast/legacy firmware loading, MQD setup for v11 SDMA queues, VM PTE update support, reset/preemption, trap and user-fence IRQ handling, user queue enablement, RAS hookup, CSA sizing, IP state dump support, and exported SDMA 6.0 IP descriptors/functions.

This version shifts from the SDMA 5.x `GFX` register naming to `QUEUE0` register naming, uses GC 11 register headers and SDMA 6 packet macros, adds user queue and fence IRQ integration, and uses `struct v11_sdma_mqd`.

## Important APIs/Data Structures

- `sdma_v6_0_ip_block`: exported `amdgpu_ip_block_version` with type `AMD_IP_BLOCK_TYPE_SDMA`, version `6.0.0`, and `sdma_v6_0_ip_funcs`.
- `sdma_v6_0_ip_funcs`: exported AMD IP function table. Unlike v5.x headers, this table is also declared by `sdma_v6_0.h`.
- `sdma_v6_0_ring_funcs`: ring operations for SDMA 6 queue submission, fences, VM flush, HDP flush, tests, register waits/writes, preemption, and reset.
- `sdma_v6_0_buffer_funcs`: copy/fill callbacks with `1 << 30` byte maxima.
- `sdma_v6_0_vm_pte_funcs`: VM PTE copy/write/set callbacks.
- `sdma_v6_0_3_ras`: RAS block stub with `amdgpu_ras_block_late_init` for SDMA IP version `6.0.3`.
- `sdma_v6_0_get_csa_info()`: reports SDMA6 CSA size `32` bytes and alignment `4` bytes.
- `sdma_reg_list_6_0`: diagnostic register list including queue0/queue1/queue2 registers and extra status registers.
- MQD setup uses `struct v11_sdma_mqd` with queue control, doorbell, CSA, and fence-address fields.

## Control Flow

Early init interprets `amdgpu_user_queue`: default/0 disables user queues while allowing kernel/user submission, `1` enables user queues, and `2` enables user queues while setting `no_user_submission`. It loads microcode through `amdgpu_sdma_init_microcode(adev, 0, true)`, installs ring/buffer/VM PTE/IRQ/MQD/RAS functions, and publishes CSA info.

Software init registers a trap IRQ and a user-fence IRQ through the SOC21 GFX IH client. It initializes one ring per SDMA instance, propagates `adev->sdma.no_user_submission` to each ring, assigns doorbells, initializes rings, sets reset capability flags, initializes SDMA RAS, allocates IP dump storage, conditionally enables `userq_mes_funcs` for `AMDGPU_HW_IP_DMA` based on IP version and firmware version, and initializes reset-mask sysfs state.

Hardware init calls `sdma_v6_0_start()` and then enables user-queue trap interrupts if user queue funcs are active. Hardware fini disables context-empty interrupts, halts engines, and drops user-queue trap IRQ references.

Start has a reduced SR-IOV VF path that disables engines and resumes rings. Bare-metal direct-load paths call `sdma_v6_0_load_microcode()`, which defaults to broadcast loading through `regSDMA0_BROADCAST_UCODE_ADDR/DATA`. It loads both control-thread and context-switch microcode from `sdma_firmware_header_v2_0`; a legacy per-instance loading path remains present but disabled by the local `use_broadcast = true`.

Ring resume configures queue0 RB sizing, pointer restore/reset, write-pointer polling addresses, read-pointer writeback, RB base, minor pointer update sequencing, doorbell registers, NBIO doorbell range from instance 0, hang watchdog, UTCL1 response/cache policy, F32 unhalt and `TH1_RESET` clear, RB enable, and IB enable. It then runs `amdgpu_ring_test_helper()`.

Soft reset stops queue0 rings, freezes and halts each instance, clears queue0 preempt, pulses `GRBM_SOFT_RESET`, and restarts SDMA. `check_soft_reset` runs IB tests on all configured instances. Per-queue reset uses `amdgpu_mes_reset_legacy_queue()`, resumes the queue instance, and completes ring reset helper state.

IRQ flow uses the GFX client. Trap IRQs decode `entry->ring_id` into queue and instance nibbles and process only queue 0 fences. Fence IRQs decode `entry->src_data[0]` as a doorbell offset and call `amdgpu_userq_process_fence_irq()` when MES is enabled.

## Dependencies

The file depends on AMDGPU core, firmware, trace, SDMA common helpers, SOC15/SOC21 register access conventions, GC 11 offsets/masks/defaults, HDP 6.0 offsets, GFX 11 IRQ source IDs, SDMA 6 packet macros, NBIO v4.3, `v11_structs.h`, MES user queue support, and AMDGPU user queue fence support.

Runtime dependencies include ring/fence/IB/writeback helpers, VM TLB flush helpers, MES queue reset and user queue functions, RAS initialization, NBIO doorbell/HDP flush helpers, `adev->sdma`, `adev->userq_funcs`, `adev->doorbell_index`, `adev->firmware.load_type`, `adev->mman`, and SR-IOV/emulation/user-queue global state.

Firmware names are declared for SDMA `6.0.0` through `6.0.3` and `6.1.0` through `6.1.4`.

## Integration Points

`sdma_v6_0_ip_block` integrates with AMDGPU IP block registration, and `sdma_v6_0_ip_funcs` is externally visible for code that needs the SDMA 6.0 function table directly. Ring funcs connect SDMA 6.0 to the scheduler, fence processing, VM management, reset, and preemption. Buffer funcs are installed unconditionally as the memory manager's SDMA copy/fill path. IRQ funcs integrate trap, user fence, and illegal-instruction sources with AMDGPU IRQ handling. User queue integration selects `userq_mes_funcs` when firmware/IP support is new enough and `disable_uq` is false. RAS integration attaches a late-init RAS block for IP `6.0.3`. CSA info integrates with SDMA context-save area allocation.

## Risks

- `sdma_v6_0_ring_get_wptr()` returns a valid pointer only for doorbell mode; non-doorbell mode leaves `wptr` as zero, unlike v5.x paths that read MMIO WPTR registers.
- `sdma_v6_0_wait_for_idle()` reads only instances 0 and 1 unconditionally, assuming two instances even though many loops use `adev->sdma.num_instances`.
- User queue support is firmware-version gated per IP version; unsupported firmware silently leaves `adev->userq_funcs[AMDGPU_HW_IP_DMA]` unset.
- Broadcast firmware loading uses instance 0 firmware for all engines; fallback legacy loading exists but is unreachable because `use_broadcast` is hardcoded true.
- Clock-gating and power-gating handlers are stubs, so any expected SDMA 6 power-management behavior must be handled elsewhere or added carefully.
- Trap IRQ instance decoding rejects `instances > 1`, which matches a two-instance assumption and would need review for future variants.
- Per-queue reset relies on MES legacy queue reset instead of the v5.x KFD suspend/SDMA reset path, so MES availability/behavior is part of reset correctness.

## Test/Build Signals

Build signals include successful resolution of GC 11 register and default macros, HDP 6.0 offsets, SDMA 6 packet macros, GFX 11 IRQ source IDs, `struct v11_sdma_mqd`, MES user queue APIs, userq fence APIs, RAS APIs, and the exported `sdma_v6_0_ip_funcs`/`sdma_v6_0_ip_block`. Runtime self-tests are `sdma_v6_0_ring_test_ring()` and `sdma_v6_0_ring_test_ib()`, which validate SDMA writes and fence completion with `0xDEADBEEF`. `sdma_v6_0_check_soft_reset()` uses IB tests to decide whether soft reset is needed. Hardware init validates each resumed ring through `amdgpu_ring_test_helper()`. IP dump/print functions expose queue/status register snapshots from `sdma_reg_list_6_0`. Firmware loading prints SDMA headers and reports whether broadcast or legacy loading is used.
