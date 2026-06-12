# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0.c

## Purpose
This file implements the single-instance JPEG v4.0 block. It updates the JPEG lifecycle to v4.0 register naming, adds SR-IOV VF startup through MMSCH initialization tables, registers JPEG RAS poison interrupts, and provides v4.0 poison status query support while reusing v2.0 ring command emitters.

## Important APIs/Data Structures
- `jpeg_v4_0_ip_block` exports the JPEG 4.0 IP descriptor.
- `jpeg_v4_0_ip_funcs` provides lifecycle, idle, power-gating, clock-gating, and state dump callbacks.
- `jpeg_v4_0_dec_ring_vm_funcs` defines the decode ring table using v4 ring pointer methods and v2.0 emitters.
- `jpeg_v4_0_ras`, `jpeg_v4_0_ras_hw_ops`, and `jpeg_v4_0_query_poison_by_instance()` implement JPEG RAS poison status support.
- `jpeg_v4_0_start_sriov()` builds an MMSCH v4.0 init table for VF ring buffer programming.

## Control Flow
Early init declares one JPEG instance/ring and installs decode, IRQ, and RAS functions. Software init registers the decode interrupt plus DJPEG/EJPEG poison interrupts, initializes JPEG state, configures a doorbell-backed ring with a VF-specific doorbell index adjustment, initializes RAS and register dump support, and publishes reset masks.

Hardware init diverges on SR-IOV. VF mode calls `jpeg_v4_0_start_sriov()`, initializes software write pointers, writes the doorbell, and marks the scheduler ready without running the normal ring test. PF mode programs NBIO doorbell range, writes `regVCN_JPEG_DB_CTRL`, and tests the ring. Normal start disables static PG and CG, programs GFX10 decode address config, enables JMI/JRBC interrupt, and initializes JRBC ring registers. Stop resets JMI, gates clocks, and re-enables static PG.

## Dependencies
The file includes amdgpu core, JPEG/PM helpers, SOC15 helpers, `jpeg_v2_0.h`, `jpeg_v4_0.h`, `mmsch_v4_0.h`, VCN 4.0 offset/mask headers, and VCN 4.0 interrupt source IDs. It relies on common JPEG RAS, ring, reset, register dump, and DPM helpers.

## Integration Points
`jpeg_v4_0_ip_block` is selected for JPEG IP 4.0. SR-IOV integration goes through `adev->virt.mm_table` and MMSCH mailbox registers. RAS integrates through `amdgpu_jpeg_ras_sw_init()` and `amdgpu_jpeg_process_poison_irq()`. Reset masks include per-queue reset only for non-VF devices.

## Risks
MMSCH table construction is sensitive to header sizes, table offsets, mailbox response status, and HDP flush ordering. VF mode skips the usual ring test, so initialization failures may surface later. RAS registration and interrupt put/get must match support checks to avoid leaking IRQ references.

## Test/Build Signals
Build should resolve v4.0 register names and MMSCH structures. Runtime signals include successful PF ring tests, successful VF MMSCH mailbox initialization, fence completion on `VCN_4_0__SRCID__JPEG_DECODE`, poison interrupt handling, and valid RAS poison status queries for JPEG0/JPEG1 sub-blocks.
