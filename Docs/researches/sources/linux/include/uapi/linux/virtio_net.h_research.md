# Research: sources/linux/include/uapi/linux/virtio_net.h

## Purpose
Defines the virtio network device ABI, including feature bits, device configuration, packet headers, control virtqueue commands, RSS/hash setup, notification coalescing, and statistics payloads.

## Important APIs/data structures
Major exports include `VIRTIO_NET_F_*` feature bits, `struct virtio_net_config`, packet headers `virtio_net_hdr_v1`, hash/tunnel variants, legacy headers, control header/ack types, RX/VLAN/MQ/RSS/hash/offload/coalescing command structures, and queue/device statistics structures.

## Control flow
A driver negotiates offload, MAC, status, multiqueue, RSS, coalescing, and stats features; reads config fields; sends/receives packet buffers prefixed by the negotiated network header; and uses the control virtqueue for mode changes, MAC/VLAN filters, queue-pair count, RSS/hash state, offload bits, coalescing, and stats queries.

## Dependencies
It includes `linux/types.h`, `linux/virtio_ids.h`, `linux/virtio_config.h`, `linux/virtio_types.h`, and `linux/if_ether.h`.

## Integration points
Integrates with guest network drivers, vhost-net, tap-backed hypervisor devices, userspace VMMs, and networking offload/RSS/statistics subsystems.

## Risks
Packet header interpretation is feature-dependent; mismatched checksum/GSO/RSC/hash flags can corrupt traffic. Control virtqueue payload sizes and endian types must remain exact. Legacy compatibility paths are easy to regress.

## Test/build signals
Runtime signals include link status, DHCP/ping throughput, checksum/GSO/USO/RSS tests, multiqueue steering, VLAN filtering, MAC changes, notification coalescing, and stats query validation.
