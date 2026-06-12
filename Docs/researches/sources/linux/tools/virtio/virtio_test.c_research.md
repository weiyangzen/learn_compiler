# Research: sources/linux/tools/virtio/virtio_test.c

## Purpose
General userspace virtio ring/vhost test harness for exercising virtqueue setup, notification, reset, and interrupt behavior.

## Important APIs/data structures
Implements `vq_notify()`, `vq_callback()`, vhost queue setup, queue reset/add helpers, device initialization, interrupt waiting, and CLI help.

Observed top-level signals: `#define _GNU_SOURCE`, `#define RANDOM_BATCH -1`, `bool vq_notify(struct virtqueue *vq)`, `void vq_callback(struct virtqueue *vq)`, `void vhost_vq_setup(struct vdev_info *dev, struct vq_info *info)`, `static void vq_reset(struct vq_info *info, int num, struct virtio_device *vdev)`, `static void vq_info_add(struct vdev_info *dev, int num)`, `static void vdev_info_init(struct vdev_info* dev, unsigned long long features)`, `static void wait_for_interrupt(struct vdev_info *dev)`, `static void help(int status)`.

## Control flow
`main()` chooses features and test parameters, allocates virtqueues, submits descriptors in batches, kicks the host side, waits for used buffers, and records success/failure.

## Dependencies
Uses getopt, poll, eventfd, assert, virtio/vhost headers, and local tools/virtio compatibility headers.

## Integration points
Primary tools/virtio executable for validating imported virtio ring behavior in userspace.

## Risks
Random batch mode and eventfd timing can expose races; host kernel interface availability determines whether the test can run.

## Test/build signals
Build `virtio_test` through the Makefile and run with default plus feature-specific options.
