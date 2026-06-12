# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v12_1.c

## Purpose

This file implements the AMDGPU MES 12.1 IP block. MES is the firmware-backed micro-engine scheduler path used to create, remove, reset, and control hardware queues, map legacy queues, invalidate TLBs by PASID, and initialize the MES scheduler/KIQ rings for each XCC. It also owns direct/backdoor firmware loading, MQD setup, aggregated doorbell setup, unmapped doorbell handling, IP block lifecycle hooks, and a late self-test that submits a small compute workload through MES.

## Important APIs/Data Structures

- `mes_v12_1_ip_block` exports the `AMD_IP_BLOCK_TYPE_MES` block version with `mes_v12_1_ip_funcs`.
- `mes_v12_1_funcs` fills `struct amdgpu_mes_funcs` for queue add/remove/map/unmap/reset, misc ops, and PASID TLB invalidation.
- `mes_v12_1_ring_funcs` implements MES ring pointer access through CPU-visible writeback memory and doorbell writes.
- MES API packets are built with unions such as `MESAPI__ADD_QUEUE`, `MESAPI__REMOVE_QUEUE`, `MESAPI__RESET`, `MESAPI__MISC`, `MESAPI_SET_HW_RESOURCES`, `MESAPI_SET_HW_RESOURCES_1`, and `MESAPI__INV_TLBS`.
- Ring/MQD setup centers on `struct amdgpu_ring`, `struct v12_1_mes_mqd`, `MES_PIPE_INST(xcc_id, pipe)`, and per-pipe/per-XCC arrays in `adev->mes`.
- Firmware handling uses `struct mes_firmware_header_v1_0`, `adev->mes.fw[]`, and BO-backed ucode/data buffers.

## Control Flow

The central command path is `mes_v12_1_submit_pkt_and_poll_completion()`: allocate a writeback status slot, lock the target MES ring, reserve ring space, attach API completion fence metadata into the packet, append a scheduler-status query packet that fences the ring, commit, then poll both ring fence and API status. Queue APIs are thin packet builders that choose the scheduler or KIQ pipe and then use this helper.

Software init sets the MES callbacks, calls `amdgpu_mes_init()`, allocates EOP buffers and MQDs for every XCC/pipe, initializes either MES rings or the legacy KIQ ring, and optionally allocates shared command buffers for unified MES multi-XCC mode. Hardware init iterates XCCs, loads or points MES firmware depending on firmware load type, enables MES, initializes KIQ and scheduler queues, sends hardware resource packets, enables unmapped doorbell handling, initializes aggregated doorbells, and queries scheduler status. Suspend calls `amdgpu_mes_suspend()` before `hw_fini`; resume reinitializes hardware before `amdgpu_mes_resume()`.

The self-test allocates metadata and queue context BOs, creates an AMDGPU VM, maps a test queue context, adds a MES queue, writes a simple compute packet that updates `SCRATCH_REG0`, rings the doorbell, polls for the expected value, removes the queue, and frees all resources.

## Dependencies

This file depends on AMDGPU core objects (`amdgpu_device`, `amdgpu_ring`, `amdgpu_mes`, BO helpers, VM helpers, fences, PASID allocation), SOC15 register access helpers, GC 12.1 register definitions, MES v12 API definitions, GFX packet helpers, and SDMA packet helpers. It also depends on external globals and feature flags such as `amdgpu_emu_mode`, `amdgpu_mes_log_enable`, `halt_if_hws_hang`, SR-IOV checks, firmware load type, XCC topology, XCP partition mode, and unified MES flags.

## Integration Points

The IP block table is consumed by AMDGPU device IP discovery and lifecycle management. `adev->mes.funcs` is the runtime dispatch table used by queue management code and KFD-facing MES operations. KIQ integration occurs through `adev->gfx.kiq[xcc_id]`, KIQ packet function callbacks, and legacy queue map/unmap helpers. VM integration appears in PASID invalidation and the self-test’s page table setup. Doorbell integration uses `adev->doorbell_index`, MES doorbell registers, and per-priority aggregated doorbell slots. Firmware integration registers required firmware names and consumes `amdgpu_mes_init_microcode()`.

## Risks

Packet layout correctness is critical because completion status is written through offsets into packet unions. Timeout handling is sensitive in emulation and SR-IOV, and the code can deliberately spin while `halt_if_hws_hang` is set. Multi-XCC cooperative mode changes the effective target XCC for queue and TLB operations; a bad master-XCC mapping can route commands incorrectly. Direct firmware loading requires BO allocation, alignment, register selection, and cache priming to match firmware expectations. The file contains a duplicated `is_aql_queue`/`gds_size` assignment in add-queue packet setup, which is harmless but easy to misread. `mes_v12_1_map_test_bo()` returns `0` even after some error paths, so self-test error propagation deserves scrutiny.

## Test/Build Signals

Compile coverage requires the GC 12.1, MES API, and packet headers to match the packet fields used here. Runtime signals include MES firmware load errors, ring buffer full messages, scheduler-status query failures, and `xcc%d: mes self test (compute) pass/failed` logs. The late init self-test is skipped for cooperative mode by the early return, so coop-mode validation depends mostly on init and queue operation behavior rather than this test path.
