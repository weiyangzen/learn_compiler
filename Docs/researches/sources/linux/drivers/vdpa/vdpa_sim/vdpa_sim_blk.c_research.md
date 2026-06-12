# Research: sources/linux/drivers/vdpa/vdpa_sim/vdpa_sim_blk.c

## Purpose
This file implements the block-device front end for the vDPA simulator. It uses the generic simulator core to expose a virtio-blk vDPA device backed by an in-memory buffer.

## Important APIs/Data Structures
`struct vdpasim_blk` embeds `struct vdpasim` and stores the backing buffer and shared-backend flag. Constants define supported virtio-blk features, capacity, maximum request sizes, and one VQ/address-space/group. Module parameter `shared_backend` controls whether devices share a global buffer. The management ops are `vdpasim_blk_dev_add` and `vdpasim_blk_dev_del`.

## Control Flow
Device add fills `vdpasim_dev_attr`, creates the simulator, chooses shared or private backing storage, and registers one VQ. Worker execution loops over ready queues, handles up to a bounded number of requests, completes descriptors, and reschedules if more work remains. Request handling parses `virtio_blk_outhdr`, validates ranges, services read/write/get-id/flush/discard/write-zeroes, writes the status byte, and completes the descriptor.

## Dependencies
The file depends on virtio-blk UAPI, block sector constants, vringh IOTLB helpers, vDPA management APIs, and the generic simulator core.

## Integration Points
The module registers a management device named `vdpasim_blk`. User space creates devices through the vDPA netlink path, which calls this file's management ops and then the shared simulator ops in `vdpa_sim.c`.

## Risks
The backend is memory-only and not persistent. Shared backend mode requires global mutex protection and can couple multiple simulator devices. Request validation must preserve the final status-byte convention. Large capacity allocation can fail, and range checks must prevent buffer overrun.

## Test/Build Signals
Runtime signals include successful `vdpasim_blk` management registration, vDPA device creation, block config reporting capacity/features, and virtio-blk requests completing with expected status. Build requires `CONFIG_VDPA_SIM_BLOCK`.
