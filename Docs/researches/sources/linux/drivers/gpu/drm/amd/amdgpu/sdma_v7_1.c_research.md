# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v7_1.c

## Purpose
`sdma_v7_1.c` implements the AMDGPU SDMA 7.1 IP block for GC 12.1-era hardware. It provides the SDMA lifecycle hooks, firmware upload, per-instance and XCC-aware register programming, ring submission, fences, VM PTE packet emission, buffer copy/fill, trap IRQ processing, soft/per-queue reset support, diagnostic state capture, and XCP suspend/resume callbacks.

## Important APIs/data structures
The exported objects are `sdma_v7_1_ip_funcs`, `sdma_v7_1_ip_block`, and `sdma_v7_1_xcp_funcs`; all are declared by `sdma_v7_1.h`. Important internal tables are `sdma_v7_1_ring_funcs`, `sdma_v7_1_vm_pte_funcs`, `sdma_v7_1_buffer_funcs`, `sdma_v7_1_trap_irq_funcs`, and `sdma_v7_1_illegal_inst_irq_funcs`. The main state objects are `struct amdgpu_device`, `struct amdgpu_sdma_instance`, `struct amdgpu_ring`, `struct amdgpu_ib`, `struct v12_sdma_mqd`, `struct sdma_firmware_header_v3_0`, and XCP instance masks.

`sdma_v7_1_get_reg_offset()` is central: it derives the physical SDMA instance with `GET_INST(SDMA0, instance)`, uses the instance's `xcc_id`, applies `num_inst_per_xcc`, and chooses the correct GC register base and per-instance offset. `sdma_reg_list_7_1[]` defines the SDMA status, queue, interrupt, VM, and debug registers captured by IP dump. Packet generation uses `sdma_v7_1_0_pkt_open.h`, GC 12.1 register field macros, and `soc_v1_0_normalize_xcc_reg_offset()` for register-write/wait packets.

## Control flow
Early initialization sets user-submission policy from `amdgpu_user_queue`, initializes SDMA firmware metadata, installs ring, buffer, VM PTE, IRQ, and MQD callbacks. `sdma_v7_1_set_ring_funcs()` also assigns each instance's `xcc_id` from its physical instance number. Software initialization registers SDMA trap interrupts, initializes one named ring per SDMA/XCC pair, maps each ring to the proper `AMDGPU_GFXHUB(xcc_id)`, enables reset masks, allocates diagnostic dump storage, and conditionally enables MES user-queue callbacks under `CONFIG_DRM_AMDGPU_NAVI3X_USERQ`.

Hardware initialization starts all instances through `sdma_v7_1_inst_start()`, while XCP callbacks start or stop only the supplied instance mask. Start flow handles SR-IOV separately, otherwise optionally uploads firmware to per-instance VRAM BOs, primes each SDMA instruction cache, waits for `ICACHE_PRIMED` and `UCODE_INIT_DONE`, enables engines, applies context-switch/timeout setup, resumes gfx rings, and stubs RLC queue resume. Ring resume programs RB/IB control, rptr/wptr and writeback addresses, doorbells, watchdog, UTCL1 policy, MCU halt/reset, and finally tests the ring.

Packet emission mirrors SDMA 7.0 but uses SDMA 7.1 packet layouts: GCR memory sync has a six-dword payload, VM copy PTE omits the trailing CPV dword used by 7.0, PTE/PDE packets explicitly request UC MTYPE and snoop, register writes/waits normalize XCC offsets, and buffer copy/fill omit v7.0 compression/DCC extensions. Trap IRQ processing maps the IH node to a logical XCC, reconstructs the SDMA physical instance from ring ID plus XCC, rejects MES user-fence trap entries on the trap path, and processes fences for queue 0.

## Dependencies
The file includes AMDGPU core, ucode, trace, SOC15, SDMA common, NBIO, MES user queue, SOC v1.0 helpers, V12 MQD layout, GC 12.1 register headers, GFX 12.1 interrupt source IDs, and `sdma_v7_1.h`. It requires firmware `amdgpu/sdma_7_1_0.bin`, AMDGPU BO allocation for direct firmware loading, ring/IB/fence/writeback helpers, IRQ registration, reset helpers, MES legacy queue reset, GFX XCC mapping callbacks, and `for_each_inst()`/instance-mask utilities.

## Integration points
The AMDGPU IP framework consumes `sdma_v7_1_ip_block` and calls `sdma_v7_1_ip_funcs` for early, software, hardware, suspend/resume, idle, reset, and diagnostics. The XCP partitioning layer consumes `sdma_v7_1_xcp_funcs` to suspend or resume selected SDMA instances. The scheduler uses `sdma_v7_1_ring_funcs`; the VM subsystem uses `sdma_v7_1_vm_pte_funcs`; memory movement uses `sdma_v7_1_buffer_funcs` with SDMA instance 0 as the buffer ring. Interrupt handling integrates with `amdgpu_fence_process()` for trap events. IP dump paths snapshot `sdma_reg_list_7_1[]` after disabling GFXOFF.

## Risks
Instance mapping is more complex than v7.0 because register offsets, ring names, VM hubs, IRQ routing, and XCP operations depend on physical SDMA IDs, logical XCC IDs, `num_inst_per_xcc`, and instance masks. In `sdma_v7_1_gfx_resume_instance()`, SR-IOV context-switch and engine enable calls pass `i` where other helpers expect an instance mask, which is sensitive for instance 0 versus higher instances. Soft reset builds its mask from `GENMASK(NUM_XCC(adev->sdma.sdma_mask) - 1, 0)`, so mask semantics deserve attention. RLC queues remain TODO. User queue behavior is compile-time gated and defaults to no user submission unless explicitly disabled with `amdgpu_user_queue=0`. Firmware loading and cleanup are per instance and must respect XCP masks.

## Test/build signals
Build signals include GC 12.1 register-field availability, SDMA 7.1 packet macros, SOC v1.0 XCC normalization helpers, XCP function type linkage, and the `MODULE_FIRMWARE("amdgpu/sdma_7_1_0.bin")` declaration. Runtime validation includes `sdma_v7_1_ring_test_ring()` writing `0xDEADBEEF` through a direct ring packet, `sdma_v7_1_ring_test_ib()` scheduling an IB and waiting on a fence, firmware init completion polling, idle wait results across all instances, trap IRQ logs, per-queue reset errors, and IP dump/register print output.
