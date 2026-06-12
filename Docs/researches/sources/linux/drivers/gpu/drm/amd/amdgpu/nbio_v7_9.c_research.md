# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c

## Purpose

This file implements NBIO 7.9 callbacks for newer multi-AID hardware. It handles HDP remap, revision and memory-size access, multi-instance SDMA and VCN doorbells, IH doorbells, doorbell aperture/interrupt control, PCIe indirect offsets including high-index offset, compute and memory partition reporting, NPS switch status, initialization fences and BACO cleanup, no-op clock-gating hooks, and PCIE_BIF RAS interrupt handling.

## Important APIs/Data Structures

- `const struct amdgpu_nbio_funcs nbio_v7_9_funcs`: exported operations table.
- `const struct nbio_hdp_flush_reg nbio_v7_9_hdp_flush_reg`: HDP flush masks including SDMA2-7 mapped onto reserved engine bits.
- `struct amdgpu_nbio_ras nbio_v7_9_ras`: PCIE_BIF RAS block and interrupt callbacks.
- `const struct amdgpu_ras_block_hw_ops nbio_v7_9_ras_hw_ops`: exposes the query callback, currently empty.
- Partition helpers: `get_compute_partition_mode`, `get_memory_partition_mode`, and `is_nps_switch_requested`.

## Control Flow

Generic setup enters through `nbio_v7_9_funcs`. SDMA doorbell programming maps a logical SDMA instance to a device instance and AID ID, writes a doorbell range entry offset by AID, then selects an S2A doorbell entry based on the instance modulo `num_inst_per_aid`. VCN doorbell programming uses the instance as AID ID and changes range size depending on GC IP 9.5.0. IH doorbell programming writes both a doorbell range entry and S2A entry.

Initialization programs XCC doorbell fences, masks GFX interrupt monitor bits, configures per-AID fences, and clears BACO dummy/en bits for non-VF devices. RAS controller handling checks BIF doorbell interrupt status, clears it, optionally queries and accumulates RAS counts, and logs NBIF error awareness. ATHUB handling clears ATHUB status and dispatches the global RAS ISR.

## Dependencies

- Includes `amdgpu.h`, `nbio_v7_9.h`, `amdgpu_ras.h`, NBIO 7.9 offsets/masks, NBIF 7.4 IRQ source IDs, and KFD ioctl definitions.
- Uses SOC15, offset, extended-instance, field, IRQ, RAS, and SR-IOV helpers.
- Depends on `adev->sdma.instance`, `adev->sdma.num_inst_per_aid`, `adev->aid_mask`, `adev->gfx.xcc_mask`, `GET_INST`, `for_each_inst`, and RAS manager/context APIs.

## Integration Points

- Installed into `adev->nbio.funcs` for NBIO 7.9 devices.
- RAS object registers PCIE_BIF RAS late init, controller IRQ, and ATHUB error-event IRQ callbacks.
- Partition-mode callbacks expose compute/memory partition state to higher-level GPU partition management.
- Doorbell callbacks integrate with SDMA, VCN, and IH setup across AIDs.
- HDP flush masks feed common flush operations for more SDMA engines than older NBIO versions.

## Risks

- `nbio_v7_9_sdma_doorbell_range` returns immediately when disabling doorbells, so disable requests do not clear programmed range/control state.
- RAS controller handling dereferences `ras` and `obj` without the same guard pattern used in NBIO 7.4; missing RAS context or manager would be unsafe.
- `nbio_v7_9_query_ras_error_count` is empty, so RAS logging can never increment counts unless implemented later.
- Clock-gating and light-sleep callbacks are empty, and state reporting is empty.
- Multi-AID doorbell programming relies on correct `aid_id`, `num_inst_per_aid`, and instance mapping; bad topology data can program wrong AID registers.

## Test/Build Signals

- Build should validate extended SOC15 access macros, reserved HDP mask fields, and RAS APIs.
- Doorbell tests should cover SDMA instances 0-3 per AID, VCN on multiple AIDs, and disable behavior.
- Partition tests should verify compute partition, NPS mode, supported-mode readback, and NPS switch-request status.
- RAS tests should confirm controller/ATHUB interrupt registration and clear behavior, while noting that count query is currently a stub.
- Multi-AID bring-up should verify XCC doorbell fences and BACO cleanup across all `adev->aid_mask` instances.
