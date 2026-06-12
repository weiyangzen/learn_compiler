# Research: sources/linux/drivers/vhost/test.c

## Purpose
`test.c` implements `/dev/vhost-test`, a minimal vhost backend used as a virtio simulator/null device. It exercises the generic vhost infrastructure with one virtqueue and no real transport backend: descriptors are consumed and completed with zero-length used entries when the test backend is enabled.

## Important APIs/Data Structures
- `struct vhost_test` embeds `struct vhost_dev` and a single `struct vhost_virtqueue`.
- `VHOST_TEST_VQ` and `VHOST_TEST_VQ_MAX` define the one-queue layout.
- `vhost_test_open()` allocates state, initializes the vq callback, and calls `vhost_dev_init()`.
- `handle_vq()` is the main queue handler; it drains output-only descriptors and adds used entries.
- `vhost_test_run()` toggles the synthetic backend by setting vq private data to the device pointer or `NULL`.
- `vhost_test_set_backend()` separately enables/disables polling around a saved static backend token.
- `vhost_test_ioctl()` handles test-specific ioctls, feature negotiation, owner reset, and generic vhost/vring ioctls.

## Control Flow
Open allocates `struct vhost_test`, a vq pointer array, installs `handle_vq_kick`, initializes shared vhost state with one queue and fairness weights, and stores the object in `file->private_data`.

`VHOST_TEST_RUN` validates a boolean run value, checks owner, validates ring access for every queue, and under each vq mutex sets backend private data to either the device pointer or `NULL`. It then initializes vring access. If a backend was already active, it flushes the device so previous work is complete.

When kicked, `handle_vq_kick()` resolves the vq and parent device and calls `handle_vq()`. The handler locks the vq, checks backend presence, disables notifications, repeatedly calls `vhost_get_vq_desc()`, rejects descriptors with input buffers or zero output length, completes each descriptor with `vhost_add_used_and_signal()`, and stops when no descriptors remain or the configured byte/packet weight is exceeded.

Release clears the backend, flushes outstanding work, stops polling/workers, cleans generic vhost resources, frees the vq pointer array, and frees the device.

## Dependencies
- Shared vhost core for owner handling, vring ioctls, descriptor fetching, used-ring updates, notifications, flush/cleanup, and polling.
- `test.h` for the test-specific ioctl command numbers.
- Misc device registration, eventfd/poll/file helpers, and kernel allocation APIs.

## Integration Points
- Exposes misc device `vhost-test` with dynamic minor.
- Userspace uses standard vhost setup ioctls plus `VHOST_TEST_RUN` and `VHOST_TEST_SET_BACKEND`.
- Feature surface is only `VHOST_FEATURES`, so this file is a compact integration test for the common vhost path.
- Default ioctls delegate to `vhost_dev_ioctl()` and then `vhost_vring_ioctl()`, matching the pattern used by full backends.

## Risks
- `vhost_test_set_backend()` uses a static `backend` token; while sufficient for a test device, it is not a real per-instance backend object and should not be copied into production backends.
- The handler only accepts TX-style output descriptors; input descriptors or zero-length chains stop queue processing.
- Poll start/stop and backend private data must remain synchronized with device flushing to avoid callbacks after release.
- Because this is intentionally minimal, it does not exercise socket, DMA, target-core, or hardware-backed paths.

## Test/Build Signals
- Build requires vhost test driver configuration and the shared vhost module.
- Runtime smoke coverage opens `/dev/vhost-test`, sets owner/memory/vring/kick/call fds, enables `VHOST_TEST_RUN`, places output descriptors, kicks the queue, and observes used-ring completion.
- Error-path tests should send invalid feature bits, invalid queue indexes, descriptors with input buffers, zero-length descriptors, and owner-reset while running.
