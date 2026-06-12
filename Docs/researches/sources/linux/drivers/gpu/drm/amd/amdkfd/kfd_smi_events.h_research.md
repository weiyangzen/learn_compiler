# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_smi_events.h

## Purpose

This header declares the KFD SMI event interface used by KFD, SVM, reset, thermal, VM fault, queue, and process lifecycle code. It is the public contract for opening an SMI event fd and publishing individual SMI event records.

## Important APIs and Data Structures

- `kfd_smi_event_open(struct kfd_node *dev, uint32_t *fd)` creates a userspace event fd for one KFD node.
- Event update functions publish reset, thermal throttle, VM fault, page fault start/end, migration start/end, queue eviction/restore, queue restore reschedule, unmap, and process start/end events.
- `struct amdgpu_reset_context` is forward-declared to avoid forcing reset headers into all includers.
- The API uses `struct kfd_node`, `struct kfd_process_device`, `struct mm_struct`, `pid_t`, `ktime_t`, and integer GPU/location fields supplied by surrounding KFD code.

## Control Flow

The header itself has no implementation flow. Its function declarations map producers in different subsystems to the central FIFO delivery implementation in `kfd_smi_events.c`. Callers pass the affected node, process id where applicable, address ranges, migration locations, triggers, and status fields; the implementation formats and dispatches the event.

## Dependencies

The declarations assume KFD private types are visible to includers or forward-declared elsewhere. Types such as `uint32_t`, `uint64_t`, `uint16_t`, `bool`, `pid_t`, and `ktime_t` must be available from kernel headers included before or by the includer.

## Integration Points

This header is included by SVM code for page fault, migration, queue restore, and unmap notifications. Reset and thermal code can include it to report device-wide events. Process-device lifecycle paths can call `kfd_smi_event_process()`.

## Risks

Because the header does not provide stubs, all builds that include SMI producer calls must link against `kfd_smi_events.c`. The API exposes text-event semantics indirectly through arguments, so additions must remain synchronized with KFD ioctl event IDs and format macros.

## Test and Build Signals

Compile success confirms all includers see the required KFD and kernel types. Link success confirms every declaration has a matching implementation. Runtime validation is indirect: event producers should create readable SMI records through fds opened by `kfd_smi_event_open()`.
