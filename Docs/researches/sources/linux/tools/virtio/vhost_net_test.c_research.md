# Research: sources/linux/tools/virtio/vhost_net_test.c

## Purpose
Userspace functional test for vhost-net style virtqueue operation through TUN/TAP, eventfds, and virtio net headers.

## Important APIs/data structures
Key helpers allocate TUN devices, create sockets, set up vhost queues, notify virtqueues, send packets, wait for interrupts, and verify receive buffers.

Observed top-level signals: `#define _GNU_SOURCE`, `#define HDR_LEN		sizeof(struct virtio_net_hdr_mrg_rxbuf)`, `#define TEST_BUF_LEN	256`, `#define TEST_PTYPE	ETH_P_LOOPBACK`, `#define DESC_NUM	256`, `static int tun_alloc(struct vdev_info *dev, char *tun_name)`, `static void vdev_create_socket(struct vdev_info *dev, char *tun_name)`, `static void vdev_send_packet(struct vdev_info *dev)`, `static bool vq_notify(struct virtqueue *vq)`, `static void vhost_vq_setup(struct vdev_info *dev, struct vq_info *info)`, `static void vq_reset(struct vq_info *info, int num, struct virtio_device *vdev)`, `static void vq_info_add(struct vdev_info *dev, int idx, int num, int fd)`.

## Control flow
`main()` parses features/options, initializes a virtual device and virtqueues, sends loopback-style packets, waits for completion, and validates returned data.

## Dependencies
Uses ioctl, poll, eventfd, sockets/TUN APIs, virtio/vhost headers, and local userspace kernel stubs.

## Integration points
Exercises vhost and virtio-ring code from tools/virtio against kernel interfaces exposed to userspace.

## Risks
Requires permissions and kernel support for TUN/vhost devices; feature negotiation mismatches or descriptor setup bugs cause hangs or failed assertions.

## Test/build signals
Build via tools/virtio Makefile and run on a host with `/dev/vhost-net` and TUN access.
