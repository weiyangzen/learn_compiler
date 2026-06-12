# Research: sources/linux/tools/virtio/vringh_test.c

## Purpose
Standalone vringh/virtqueue correctness and performance test exercising user-memory ranges, event index behavior, and parallel paths.

## Important APIs/data structures
Defines notification callbacks, range lookup helpers, CPU selection, `vringh_get_head()` test access, and a large `main()` covering feature modes.

Observed top-level signals: `#define _GNU_SOURCE`, `#define USER_MEM (1024*1024)`, `#define RINGSIZE 256`, `#define ALIGN 4096`, `#define NUM_XFERS (10000000)`, `static bool never_notify_host(struct virtqueue *vq)`, `static void never_callback_guest(struct virtqueue *vq)`, `static bool getrange_iov(struct vringh *vrh, u64 addr, struct vringh_range *r)`, `static bool getrange_slow(struct vringh *vrh, u64 addr, struct vringh_range *r)`, `static bool parallel_notify_host(struct virtqueue *vq)`, `static bool no_notify_host(struct virtqueue *vq)`, `static void find_cpus(unsigned int *first, unsigned int *last)`.

## Control flow
`main()` configures vringh modes, creates guest/host ring state, transfers many buffers, validates ordering/data, and optionally runs parallel producer/consumer paths.

## Dependencies
Uses kernel virtio/vringh headers, local compatibility stubs, scheduler APIs, and userspace memory buffers.

## Integration points
Validates `vringh` code built into tools/virtio alongside `virtio_ring`.

## Risks
Large transfer counts make failures expensive to bisect; range callbacks and memory barriers are high-risk correctness points.

## Test/build signals
Build `vringh_test` and run default, `--eventidx`, `--virtio-1`, `--slow-range`, `--fast-vringh`, and `--parallel` modes.
