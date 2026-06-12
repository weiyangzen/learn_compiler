# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0_3.c

## Purpose
This file implements the JPEG v4.0.3 block for multi-ring and potentially multi-instance hardware. It supports up to `AMDGPU_MAX_JPEG_RINGS_4_0_3` decode rings per JPEG instance, per-AID VM hub selection, SR-IOV MMSCH startup, RRMT-aware register offset normalization, per-core stall reset, and extended RAS/ACA error reporting.

## Important APIs/Data Structures
- `jpeg_v4_0_3_ip_block` exports the JPEG 4.0.3 IP descriptor.
- `jpeg_v4_0_3_dec_ring_vm_funcs` provides decode ring callbacks for all v4.0.3 rings.
- Exported ring emitters include v4.0.3-specific IB, fence, VM flush, HDP flush, nop, start/end, register write, and register wait helpers.
- `amdgpu_ih_srcid_jpeg[]` maps eight JPEG decode ring source IDs to ring indices.
- `jpeg_v4_0_3_core_reg_offset()` computes per-pipe JRBC register offsets.
- `jpeg_v4_0_3_ras_hw_ops`, `jpeg_v4_0_3_aca_info`, and `jpeg_v4_0_3_ras` implement RAS count/reset, poison status, and ACA binding.

## Control Flow
Early init sets the ring count, installs ring/IRQ/RAS callbacks, and computes each instance's AID ID. Software init registers one decode interrupt source per ring plus poison interrupts, initializes common JPEG state, configures each ring with per-instance VM hub and PF/VF doorbell offsets, records per-ring scratch/pitch registers, optionally initializes RAS, sets up register dumps, and publishes reset masks.

PF hardware init detects RRMT, programs doorbell ranges and `regVCN_JPEG_DB_CTRL` offsets per ring, then tests each ring. VF hardware init builds and sends MMSCH v4.0.3 initialization tables for each JPEG instance, resets write pointers, writes doorbells, and marks schedules ready. Normal start powers each instance, disables anti-hang and clock gating, programs tiling registers, enables JMI, then initializes every JRBC pipe. Stop resets JMI and reenables clock gating/anti-hang.

Command emission uses v4.0.3 internal offsets. Register wait/write helpers normalize offsets unless RRMT is enabled. Start/end packets are suppressed in SR-IOV and otherwise select MMHUB deep-sleep registers by MMHUB IP version. Interrupt processing maps `entry->node_id` through `node_id_to_phys_map`, finds the matching AID instance, and dispatches fences by JPEG decode source ID.

## Dependencies
The file depends on amdgpu core, `amdgpu_jpeg.h`, SOC15 helpers, `jpeg_v2_0.h`, `jpeg_v4_0_3.h`, `mmsch_v4_0_3.h`, VCN 4.0.3 offset/mask headers, and VCN 4.0 interrupt IDs. It also uses RAS helpers, ACA helpers, node/AID topology data, VCN reset mutexes, and common JPEG ring tests.

## Integration Points
The IP descriptor integrates with ASIC discovery for JPEG v4.0.3 hardware. Ring callbacks are reused by v5.0.0 for command emission. RAS integrates with `amdgpu_jpeg_process_poison_irq`, `amdgpu_ras_inst_query_ras_error_count()`, `amdgpu_ras_bind_aca()`, and the common JPEG RAS late init path. Per-core reset coordinates with the corresponding VCN instance's `engine_reset_mutex`.

## Risks
There are several subtle correctness points: `jpeg_v4_0_3_is_idle()` initializes `ret` to false and ANDs status bits, which makes the function report false regardless of hardware status. `jpeg_v4_0_3_start_sriov()` contains a duplicate `table_size` declaration in the shown source, which is a build risk unless hidden by local edits elsewhere. Multi-ring doorbell offsets, pipe offsets, RRMT normalization, and AID mapping all need to stay synchronized with hardware topology. The HDP flush callback intentionally does nothing because JPEG HDP flush is unsafe with RRMT.

## Test/Build Signals
Build signals include successful compilation of MMSCH v4.0.3 table code and ACA/RAS references. Runtime signals include successful ring tests for all PF rings, successful VF MMSCH mailbox responses, correct fence routing for all eight decode interrupt sources, working per-ring reset after timeouts, and RAS count/reset plus ACA binding on supported hardware.
