# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4_2.c

## Purpose

This file implements a later SDMA v4.4.x AMDGPU IP block, exported as `sdma_v4_4_2_ip_block`, for IP versions 4.4.2, 4.4.4, and 4.4.5. It provides firmware setup, instance-aware register access, graphics ring setup, optional page-ring plumbing, queue reset/restore hooks, XCP suspend/resume support, interrupt handling, clock-gating, debug dumps, buffer and VM packet emission, and modern RAS/ACA integration.

Compared with `sdma_v4_0.c`, this implementation is more partition-aware: SDMA instances have AID IDs, XCP operations can suspend/resume selected instance masks, interrupt handling maps node IDs to AID-backed instances, and per-queue reset support is conditionally enabled from firmware and PMFW/MEC capability checks.

## Important APIs and Data Structures

- `sdma_v4_4_2_ip_funcs`: lifecycle callbacks for early/late/software/hardware init, suspend/resume, idle checks, clock/power-gating, and IP dump capture/printing.
- `sdma_v4_4_2_ip_block`: exported IP block descriptor for SDMA 4.4.2.
- `sdma_v4_4_2_xcp_funcs`: exported XCP suspend/resume callbacks operating on an instance mask.
- `sdma_v4_4_2_ring_funcs` and `sdma_v4_4_2_page_ring_funcs`: ring function tables with 64-bit pointers, IB/fence/sync/VM flush helpers, register wait/write helpers, and queue reset callbacks.
- `sdma_v4_4_2_sdma_funcs`: SDMA instance callbacks for stopping, restoring, and soft-resetting kernel queues.
- `sdma_v4_4_2_vm_pte_funcs` and `sdma_v4_4_2_buffer_funcs`: VM page table and buffer copy/fill packet emitters.
- `sdma_reg_list_4_4_2`: register list for IP dump capture.
- RAS data includes UE status register lists, memory ID names, ACA bank operations, `sdma_v4_4_2_ras_hw_ops`, and `sdma_v4_4_2_ras`.

## Control Flow

`sdma_v4_4_2_early_init()` loads shared SDMA firmware for supported v4.4.x versions, optionally enables page queues if firmware support ever returns true, installs ring/buffer/VM/IRQ/RAS callbacks, and returns. `sdma_v4_4_2_set_ring_funcs()` also records each instance AID ID from physical instance mapping. `sdma_v4_4_2_late_init()` resets RAS counters when persistent harvesting is unavailable and updates the supported reset mask after SMU capability setup.

`sdma_v4_4_2_sw_init()` registers trap, ECC, VM hole, invalid doorbell, poll timeout, SRBM write, and context-empty IRQ IDs per SDMA instance per AID. It initializes per-instance reset mutexes, guilty queue flags, SDMA queue functions, graphics ring doorbells, VM hub selection based on AID, optional page rings, supported reset defaults, RAS software state, IP dump memory, and SDMA reset-mask sysfs state.

Hardware init computes an all-instance mask, programs golden registers for non-SR-IOV devices, and calls `sdma_v4_4_2_inst_start()`. Instance start can load microcode when PSP firmware loading is not used, unhalt engines, enable context switching, resume graphics/page rings with or without pointer restoration, enable UTC L1 and context-empty interrupts on older versions, perform RLC resume, and run ring tests. Suspend/fini disables context switching and engines and releases ECC IRQs where needed.

Queue reset flow is a key path. `sdma_v4_4_2_stop_queue()` rejects SR-IOV, detects whether graphics/page queues are selected and therefore guilty, caches current read pointers, and stops the selected engine's queues. `sdma_v4_4_2_restore_queue()` waits for unhalt and restarts the instance with `restore = true`, causing ring resume to restore cached read pointers or skip guilty queues by advancing RPTR to WPTR. The ring `reset` callback wraps `amdgpu_sdma_reset_engine()` with KFD suspend/resume.

Interrupt flow maps IH client ID to an SDMA instance-in-AID and then uses `entry->node_id` plus `node_id_to_phys_map[]` to locate the exact logical instance. Trap IRQs process graphics or page fences by ring ID. Other IRQ handlers log decoded VM address/PASID/task context. ECC IRQs use common SDMA ECC processing, while context-empty IRQs are debug-only.

RAS flow uses common register-list helpers to query/reset UE counters per physical SDMA instance and records counts with socket/die information. RAS late init also binds ACA handling so relevant SMU ACA banks are parsed and validated against SDMA error codes.

## Dependencies

The file depends on AMDGPU core, XCP, firmware, tracing, reset, RAS, SOC15, generated SDMA 4.4.2 register headers, Vega10 SDMA packet definitions, and SDMA IRQ source IDs. Key external helpers include `amdgpu_sdma_init_microcode()`, `amdgpu_ring_init()`, `amdgpu_ring_test_helper()`, `amdgpu_sdma_ras_sw_init()`, `amdgpu_sdma_sysfs_reset_mask_init()`, `amdgpu_dpm_reset_sdma()`, `amdgpu_dpm_reset_sdma_is_supported()`, `amdgpu_ras_inst_query_ras_error_count()`, `amdgpu_ras_bind_aca()`, and KFD suspend/resume wrappers.

## Integration Points

- Exported `sdma_v4_4_2_ip_block` integrates with AMDGPU IP discovery/registration.
- Exported `sdma_v4_4_2_ip_funcs` and `sdma_v4_4_2_xcp_funcs` integrate normal lifecycle and per-partition lifecycle control.
- Ring callbacks integrate with AMDGPU scheduling, IB submission, fence processing, register waits, and queue reset.
- `adev->sdma.instance[i].funcs` provides SDMA-specific stop/start/reset callbacks to reset infrastructure.
- `adev->mman.buffer_funcs` and `adev->mman.buffer_funcs_ring` let memory management issue SDMA copies/fills.
- `amdgpu_sdma_set_vm_pte_scheds()` routes VM page table updates through SDMA.
- RAS and ACA hooks integrate with AMDGPU RAS query/reset, late init, and error-bank parsing.

## Risks

- `sdma_v4_4_2_fw_support_paging_queue()` currently returns false for all handled versions, so page-ring code is largely dormant and may be less exercised.
- Interrupt remapping in SR-IOV and AID/node-id matching is subtle; incorrect `node_id_to_phys_map` or instance metadata can route fences to the wrong ring.
- Per-queue reset support depends on GC IP version, MEC firmware version, PMFW support, and debug flags, so reset behavior changes across firmware combinations.
- `sdma_v4_4_2_ring_emit_fence()` uses `BUG_ON()` for unaligned fence addresses, which is more severe than the v4.0 `WARN_ON()` path.
- RLC compute queue handling and IP-level soft reset remain TODO/empty.
- The reset path intentionally keeps firmware running during full reset under certain conditions; changing halt sequencing can break reset handshakes.
- ACA validation is tied to SMU bank instance IDs and a small static SDMA error code table.

## Test and Build Signals

Compile-time signals include successful resolution of exported IP/XCP symbols, generated register definitions, RAS/ACA types, and reset helpers. Runtime smoke tests are `sdma_v4_4_2_ring_test_ring()` and `sdma_v4_4_2_ring_test_ib()`, both writing `0xDEADBEEF` through SDMA and validating completion. Hardware init also tests every active graphics ring and optional page ring. Additional validation signals include successful sysfs reset-mask setup, RAS query/reset results, ACA binding, queue reset/restore success, XCP suspend/resume over instance masks, and idle wait timeout behavior.
