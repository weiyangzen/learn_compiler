# Research: sources/linux/drivers/platform/raspberrypi/vchiq-interface/vchiq_dev.c

## Purpose
This file implements the optional `/dev/vchiq` userspace ABI. It translates ioctl requests into VCHIQ core operations, manages per-file instances and user services, handles message completion queues, supports bulk-transfer waits, and provides 32-bit compat ioctl translations.

## Important APIs/Data Structures
- `vchiq_fops` supplies `.open`, `.release`, `.unlocked_ioctl`, and optional `.compat_ioctl`.
- `vchiq_miscdev` registers the misc character device named `vchiq`.
- `struct user_service` instances, allocated in `vchiq_ioc_create_service()`, carry userspace userdata, VCHI message queues, close state, and completions.
- `vchiq_ioc_queue_message()`, `vchiq_ioc_dequeue_message()`, `vchiq_ioc_await_completion()`, and `vchiq_irq_queue_bulk_tx_rx()` implement the main data paths.
- Compat structs mirror ioctl payloads with `compat_uptr_t` pointers.

## Control Flow
Open checks that VideoCore is initialized, allocates a `vchiq_instance`, records the caller TGID, initializes completion and bulk waiter state, and creates debugfs entries. Ioctl dispatch handles connection, shutdown, service creation/removal/close, message queueing, bulk transmit/receive, await completion, dequeue message, config, client ID, use/release, service options, library version, and close-delivered acknowledgment. Service callbacks from the platform layer add completion records or queue VCHI-style messages. Await completion copies headers into user-provided buffers and releases claimed messages. Release marks the instance closing, wakes waiters, terminates all services, drains queued messages and completions, releases the peer use count, frees bulk waiters, removes debugfs, and frees the instance.

## Dependencies
The file depends on miscdevice registration, user copy helpers, compat ioctl infrastructure, VCHIQ core/platform/debugfs APIs, completions, mutexes, spinlocks, and per-instance service lifetime managed by krefs.

## Integration Points
`vchiq_arm.c` calls `vchiq_register_chrdev()` and `vchiq_deregister_chrdev()`. Userspace libraries interact through the ioctl definitions in `vchiq_ioctl.h`. The core invokes `service_callback()` to feed the completion queue. Debugfs entries are tied to each file instance.

## Risks
This is a userspace-facing ABI, so pointer validation, size checks, and compat translations are critical. Blocking calls must correctly handle signals and preserve bulk waiters for retries. Service close delivery uses extra references and can leak or stall if userspace does not acknowledge as expected. Release must unwind partially closed services without leaving claimed messages or pinned bulk resources.

## Test/Build Signals
Build requires `CONFIG_VCHIQ_CDEV`. Runtime signals include `/dev/vchiq` registration, successful `CONNECT`, service create/open, message queue/dequeue, `AWAIT_COMPLETION`, bulk transmit/receive including interrupted blocking cases, 32-bit compat ioctl coverage, and clean instance teardown on close.
