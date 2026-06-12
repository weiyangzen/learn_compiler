# Research: sources/linux/include/uapi/drm/qaic_accel.h

## Purpose
This header defines the DRM accelerator UAPI for Qualcomm Cloud AI devices. It exposes management-message transactions, GEM buffer allocation/mapping, BO slicing, execution, partial execution, waits, performance statistics, and slice detach operations.

## Important APIs/Data Structures
The ioctl numbers are `DRM_QAIC_MANAGE`, `CREATE_BO`, `MMAP_BO`, `ATTACH_SLICE_BO`, `EXECUTE_BO`, `PARTIAL_EXECUTE_BO`, `WAIT_BO`, `PERF_STATS_BO`, and `DETACH_SLICE_BO`. Management traffic is composed from `qaic_manage_msg`, `qaic_manage_trans_hdr`, passthrough, DMA transfer, activate/deactivate, and status transaction structs. Data movement uses `qaic_create_bo`, `qaic_mmap_bo`, `qaic_attach_slice_hdr`, `qaic_attach_slice_entry`, `qaic_execute_entry`, `qaic_partial_execute_entry`, `qaic_execute`, and `qaic_wait`. Synchronization for slices is described by `qaic_sem`, with semaphore command and sync-fence flags. Performance reporting uses `qaic_perf_stats` and `qaic_perf_stats_entry`.

## Control Flow
Userspace sends a bounded management message containing one or more typed transactions for device status, activation, DMA setup, partition validation, or termination. It creates a BO, obtains an mmap offset if CPU access is needed, attaches slice metadata to associate regions of the BO with DBC queues, semaphore operations, device addresses, and doorbell writes, then submits BO handles through execute or partial-execute calls. A wait ioctl blocks on a submitted BO for a DBC and timeout, and perf-stats queries return queue and latency metrics.

## Dependencies
The header includes `drm.h` and relies on Linux UAPI integer types via that include path. It depends on DRM ioctl encoding, GEM handles, userspace pointers stored in `__u64`, and the QAIC device/firmware protocol for transaction types, DBC identifiers, queue sizes, and doorbell semantics.

## Integration Points
The management-message ABI is the handoff between userspace runtime libraries and device firmware. BO ioctls integrate with DRM GEM memory management and `mmap()`. Slice and execute structs integrate with device queueing, DMA directions, sync fences, and doorbell programming. Perf stats integrate with runtime profiling and scheduling feedback.

## Risks
The biggest risks are malformed transaction lengths/counts, non-little-endian or incorrectly padded passthrough payloads, nonzero padding fields, invalid DBC IDs, and slice descriptors whose offsets/sizes exceed the BO. Semaphore bit ranges are narrow, so userspace must mask values and indices correctly. Partial execution must not resize beyond original BO size; zero resize has a special meaning of no DMA transfer.

## Test/Build Signals
The header should pass UAPI compilation and ioctl-number stability checks. Behavioral tests should cover maximum management message length, transaction parsing, padding rejection, BO create/map, attach/execute/wait/detach sequencing, semaphore command validation, partial-execute resize boundaries, and perf-stat buffer sizing.
