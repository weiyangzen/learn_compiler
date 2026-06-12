# Research: sources/linux/drivers/vdpa/vdpa_sim/vdpa_sim_net.c

## Purpose
This file implements the network-device front end for the vDPA simulator. It creates a virtio-net vDPA device with RX/TX queues, a control virtqueue, loopback-style packet handling, MAC/MTU config, and vendor stats.

## Important APIs/Data Structures
`struct vdpasim_net` embeds `struct vdpasim` and adds RX/TX/control-queue stats plus a packet buffer. Feature constants include MAC, STATUS, MTU, CTRL_VQ, and CTRL_MAC_ADDR. Management callbacks are `vdpasim_net_dev_add`, `vdpasim_net_dev_del`, and `vdpasim_net_set_attr`.

## Control Flow
Device add fills simulator attributes for three VQs, two address spaces, and two groups, creates the core simulator, initializes config, stats, buffer, and registers the vDPA device. Worker execution handles control-queue commands first, then pulls TX descriptors, filters destination MAC/broadcast/multicast, pushes accepted packets to RX descriptors, completes descriptors, updates stats, and reschedules after a small batch. The control VQ currently handles MAC address update commands.

## Dependencies
The file depends on virtio-net UAPI, ethernet helpers, vringh IOTLB helpers, netlink attributes for vendor stats, u64 stats synchronization, and the generic simulator core.

## Integration Points
The module registers a management device named `vdpasim_net` with net-specific config attributes for MAC, MTU, and features. The vDPA core calls the generic simulator ops while device-specific work/config/stats hooks are supplied here.

## Risks
Packet processing is a simple simulator path, not a full network backend. Receive filtering only accepts broadcast, multicast, or configured MAC destinations. Stats updates occur outside the main mutex with u64 stats synchronization. Control-queue support is narrow and defaults unsupported commands to error.

## Test/Build Signals
Runtime signals include `vdpasim_net` management-device registration, successful vDPA net device creation, link-up config status, MAC/MTU provisioning, TX-to-RX loopback for accepted packets, and vendor stats for queues 0, 1, and 2.
