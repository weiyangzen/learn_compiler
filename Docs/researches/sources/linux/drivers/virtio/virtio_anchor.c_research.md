# Research: sources/linux/drivers/virtio/virtio_anchor.c

## Purpose

`virtio_anchor.c` provides a tiny anchor object and exported callback for virtio memory-access policy. It lets other code require restricted memory access while giving virtio core a default callback when no stricter policy is installed.

## Important APIs/Data Structures

- `virtio_require_restricted_mem_acc()` is an exported helper that always returns true.
- `virtio_check_mem_acc_cb` is an exported function pointer initialized to `virtio_no_restricted_mem_acc()`, which returns false.
- The virtio core calls `virtio_check_mem_acc_cb()` during feature validation.

## Control Flow

By default, the callback reports that restricted memory access is not required. If another component assigns `virtio_check_mem_acc_cb` to `virtio_require_restricted_mem_acc()` or an equivalent function, `virtio_features_ok()` in `virtio.c` requires modern virtio (`VIRTIO_F_VERSION_1`) and `VIRTIO_F_ACCESS_PLATFORM` before accepting the device.

## Dependencies

The file depends on `linux/virtio.h` and `linux/virtio_anchor.h`. It has no device or module lifecycle of its own; it is built when `CONFIG_VIRTIO_ANCHOR` is selected.

## Integration Points

- Selected by `CONFIG_VIRTIO`.
- Used by `virtio.c` through `virtio_check_mem_acc_cb`.
- Provides a stable exported symbol target for subsystems that need to enforce restricted memory access.

## Risks

- Because `virtio_check_mem_acc_cb` is a global function pointer, policy changes affect all virtio feature validation.
- The file does not provide locking around callback replacement; callers that change it must ensure safe ordering.
- Returning true can reject legacy or non-`ACCESS_PLATFORM` devices.

## Test/Build Signals

Build signals are symbol export resolution under `CONFIG_VIRTIO_ANCHOR`. Runtime signals appear indirectly: with the default callback, virtio devices are not rejected for missing restricted-memory features; with a stricter callback, incompatible devices fail feature validation in `virtio.c`.
