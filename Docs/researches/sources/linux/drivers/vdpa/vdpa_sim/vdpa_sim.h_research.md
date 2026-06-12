# Research: sources/linux/drivers/vdpa/vdpa_sim/vdpa_sim.h

## Purpose
This header defines the shared simulator data model and helper API used by generic simulator core and net/block simulator front ends.

## Important APIs/Data Structures
`VDPASIM_FEATURES` defines common virtio features: ANY_LAYOUT, VERSION_1, and ACCESS_PLATFORM. `struct vdpasim_virtqueue` stores vringh state, in/out iovs, head, readiness, queue addresses, queue size, and callback. `struct vdpasim_dev_attr` describes a simulator type. `struct vdpasim` embeds `struct vdpa_device`, VQs, worker, config, IOTLBs, feature/status/generation state, address-space/group counts, and locks. Helper functions convert virtio endian fields according to negotiated version.

## Control Flow
The header has no standalone runtime flow. Front ends fill `vdpasim_dev_attr` and call `vdpasim_create`; the core stores and uses those attributes while executing vDPA callbacks and worker functions.

## Dependencies
It includes IOVA, vringh, vDPA, virtio byteorder, vhost IOTLB, and virtio config UAPI headers.

## Integration Points
This header is the local ABI between `vdpa_sim.c`, `vdpa_sim_net.c`, and `vdpa_sim_blk.c`. It exposes the simulator object layout so front ends can embed `struct vdpasim` in larger device-specific structs.

## Risks
Front ends directly access shared fields such as `vqs`, `config`, `features`, `status`, and `mutex`, so layout and locking expectations are tightly coupled. Endian helpers assume no cross-endian support beyond current legacy/VERSION_1 logic.

## Test/Build Signals
Compile success validates that simulator front ends and core agree on object layout and callbacks. Runtime validation comes from net/block simulator device creation and descriptor processing through shared VQ structures.
