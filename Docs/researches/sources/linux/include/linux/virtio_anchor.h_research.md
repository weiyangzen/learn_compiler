# Research: sources/linux/include/linux/virtio_anchor.h

## Purpose
Declares an optional hook for checking whether a virtio device requires restricted memory access. It provides a central callback slot that can be set by code enforcing memory-access policy.

## Important APIs/Data Structures
Exports `virtio_require_restricted_mem_acc`, the callback pointer `virtio_check_mem_acc_cb`, and `virtio_set_mem_acc_cb` when restricted memory access support is enabled. Disabled builds turn setter calls into no-ops.

## Control Flow
Policy code installs a callback through `virtio_set_mem_acc_cb`. Virtio code calls `virtio_require_restricted_mem_acc` for a device, which consults the callback when present and returns the policy result.

## Dependencies
Forward-declares `struct virtio_device`. It depends on virtio core and the configuration that enables restricted memory access behavior.

## Integration Points
Used by confidential-computing, trusted I/O, or platform policy paths that need virtio devices to opt into restricted memory handling.

## Risks
A global callback pointer must be installed before devices needing the policy are evaluated. Disabled stubs can silently remove enforcement if the configuration is absent. The callback must not create recursion into virtio registration paths.

## Test/Build Signals
Build signals are configs with and without restricted memory access support. Runtime validation includes callback installation, policy decisions per device, default behavior with no callback, and disabled-config no-op behavior.
