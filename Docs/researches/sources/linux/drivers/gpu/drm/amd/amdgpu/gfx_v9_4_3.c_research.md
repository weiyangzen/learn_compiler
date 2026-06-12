# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3.c

## Purpose
This file implements the AMDGPU GFX 9.4.3 IP block, including compute queue bring-up, RLC and MEC firmware handling, KIQ/KCQ queue management, per-XCC initialization, interrupt handling, clock-gating controls, RAS support, IP-state dumping, and XCP suspend/resume callbacks. It targets multi-XCC GC 9.4.x/9.5-era devices and is compute-heavy: graphics-ring support is minimal while MEC compute rings, KIQ packets, cleaner shader integration, and partition-aware resume paths are central.

## Important APIs and Data Structures
- `gfx_v9_4_3_ip_block` publishes the `amdgpu_ip_block_version` with `amd_ip_funcs` lifecycle hooks.
- `gfx_v9_4_3_xcp_funcs` provides per-instance suspend/resume for XCP partition management.
- `gfx_v9_4_3_ras` and `gfx_v9_4_3_ras_ops` expose GFX RAS query/reset/watchdog behavior.
- `gfx_v9_4_3_ring_funcs_compute` and `gfx_v9_4_3_ring_funcs_kiq` define ring callbacks for IB emission, fences, VM flushes, register access, soft recovery, cleaner shader launch, and queue reset.
- `gfx_v9_4_3_kiq_pm4_funcs` emits PM4 packets for KIQ queue resource setup, map/unmap, status query, TLB invalidation, and queue reset.
- RAS enum and table blocks map GFX memory IDs to register pairs and instance counts for CE/UE counting.

## Control Flow
Initialization starts with `early_init`, which sets ring, IRQ, GDS, RLC, and KIQ PM4 function tables, initializes RLCG register access metadata, then requests RLC and MEC firmware. `sw_init` chooses cleaner shader support from IP and MEC firmware version, initializes RLC and MEC BOs, registers IRQ sources, creates compute rings across XCC/MEC/pipe/queue topology, initializes KIQ/MQD storage per XCC, computes supported reset modes, initializes GFX config/RAS/sysfs, and allocates IP dump buffers. `hw_init` uploads the cleaner shader, programs golden registers for physical functions, initializes constants per XCC, resumes RLC, then resumes CP/KIQ/KCQ rings and ring-tests each compute queue.

Runtime command emission flows through ring callbacks. Compute IBs emit `PACKET3_INDIRECT_BUFFER`; fences use `RELEASE_MEM`; register waits use `WAIT_REG_MEM`; VM flushes delegate to GMC TLB flush helpers; KIQ fences use `WRITE_DATA` plus optional interrupt register writes. Queue reset first tries KIQ `UNMAP_QUEUES` and remap; if unavailable or unsuccessful, it falls back to per-pipe reset when firmware support is advertised. Suspend/hw_fini disables IRQs, KCQs, KIQs, and MEC parsing per XCC.

## Dependencies
The file depends on core AMDGPU structures and helpers from `amdgpu.h`, `amdgpu_gfx.h`, SOC15 register helpers, GC 9.4.3 register offset/mask headers, v9 MQD layout definitions, GFX IRQ source IDs, XCP helpers, ACA/RAS helpers, and the embedded cleaner shader header. It also consumes firmware through `amdgpu_ucode_request` and module firmware declarations for `gc_9_4_3`, `gc_9_4_4`, and `gc_9_5_0` RLC/MEC images.

## Integration Points
The exported IP block is the device-discovery entry point for this GFX generation. Ring function tables integrate with AMDGPU scheduler/fence/IB code. KIQ PM4 callbacks integrate with generic KIQ queue management. RLC callbacks plug into `adev->gfx.rlc.funcs`. RAS hooks plug into the GFX RAS block and ACA bank parsing. XCP callbacks let partition control resume or suspend selected XCC instances. Cleaner shader support is wired into the generic GFX cleaner shader setup and the compute ring `emit_cleaner_shader` callback.

## Risks
The code is highly register-order sensitive: RLC safe mode, GRBM selection, and per-XCC `GET_INST` addressing must be correct before writes. Firmware version gates control cleaner shader and queue/pipe reset availability, so incorrect version assumptions can expose unsupported packets or reset flows. SR-IOV paths intentionally skip or alter hardware programming and can diverge from physical-function behavior. The RAS tables are long and positional; mismatches between CE/UE arrays, memory-id tables, and register instance counts can produce wrong diagnostics. Queue reset depends on KIQ health, so a failing KIQ may force pipe reset or return errors.

## Test and Build Signals
Build signals include successful compilation of GC 9.4.3 register names, MQD structures, firmware declarations, and ring callback signatures. Runtime signals include firmware request success, successful RLC/MEC BO allocation, `amdgpu_ring_test_helper` passing for all compute rings, `gfx_v9_4_3_ring_test_ring` writing `0xDEADBEEF` to scratch, successful IB writeback tests, no timeout in RLC safe-mode/serdes/HQD-active polling loops, and valid IP dump/RAS output. Fault paths are observable through privileged-register, bad-opcode, privileged-instruction, EOP, and RAS error reporting logs.
