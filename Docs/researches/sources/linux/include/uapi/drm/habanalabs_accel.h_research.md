# Research: sources/linux/include/uapi/drm/habanalabs_accel.h

## Purpose

`habanalabs_accel.h` defines the DRM accelerator UAPI for Habana Labs / Intel Gaudi-family AI accelerators and earlier Goya devices. It describes ASIC-specific queue and engine IDs, device information queries, command-buffer management, command submission, waits, memory management, debug/profile controls, event notification, security attestation, and error-reporting payloads.

## Important APIs/Data Structures

- ASIC constants reserve SRAM, sync objects, monitors, timestamp buffer capacity, and command-buffer size limits.
- Queue and engine enums enumerate Goya, Gaudi, and Gaudi2 queue/engine IDs; comments explain legacy queue mode versus firmware-scheduled stream mode on Gaudi2 and later.
- Device metadata and status are retrieved through `HL_INFO_*` opcodes and structs such as `hl_info_hw_ip_info`, `hl_info_dram_usage`, `hl_info_hw_idle`, `hl_info_device_status`, `hl_info_clk_rate`, `hl_info_sync_manager`, `hl_info_cs_counters`, and `hl_info_power`.
- Error/event payloads include CS timeout, RAZWI, undefined opcode, hardware error, firmware error, engine error, page fault, and user mapping structs.
- Security-related structs include `hl_info_sec_attest` and `hl_info_signed`.
- `struct hl_info_args` is the central info ioctl argument, carrying an operation, return pointer/size, and operation-specific selector union.
- Command-buffer management uses `hl_cb_in`, `hl_cb_out`, `union hl_cb_args`, `HL_CB_OP_*`, and `HL_CB_FLAGS_*`.
- Command submission uses fixed-size `hl_cs_chunk`, `hl_cs_in`, `hl_cs_out`, `union hl_cs_args`, many `HL_CS_FLAGS_*`, and `enum hl_engine_command`.
- Waiting uses `hl_wait_cs_in`, `hl_wait_cs_out`, `union hl_wait_cs_args`, interrupt wait flags, multi-CS limits, status values, and timestamp flags.
- Memory management uses `hl_mem_in`, `hl_mem_out`, `union hl_mem_args`, `HL_MEM_OP_*`, and memory flags for allocation, mapping, unmapping, block mapping, dma-buf export, and timestamp pool allocation.
- Debug/profile control uses ETR/ETF/STM/BMON/SPMU parameter structs and `hl_debug_args`.
- Public ioctls are `DRM_IOCTL_HL_INFO`, `DRM_IOCTL_HL_CB`, `DRM_IOCTL_HL_CS`, `DRM_IOCTL_HL_WAIT_CS`, `DRM_IOCTL_HL_MEMORY`, and `DRM_IOCTL_HL_DEBUG`, with `HL_COMMAND_START`/`HL_COMMAND_END` bounding the command range.

## Control Flow

A userspace runtime first calls `DRM_IOCTL_HL_INFO` to discover device type, memory layout, enabled engines, interrupts, firmware versions, and feature limits. It allocates or maps memory with `DRM_IOCTL_HL_MEMORY`, creates command buffers with `DRM_IOCTL_HL_CB` when host DMA-able CBs are needed, prepares `hl_cs_chunk` arrays for restore and execution phases or engine-control operations, and submits them through `DRM_IOCTL_HL_CS`. Successful submissions return sequence numbers or signal reservation handles, which are later passed to `DRM_IOCTL_HL_WAIT_CS` for completion, interrupt, timestamp, or multi-CS waits.

Special flows are merged into the CS ioctl via flags: signal/wait/collective wait, staged submissions, encapsulated signal reservation/unreservation, custom timeouts, engine core commands, PCI HBW write flushes, and engine stall/resume commands. Debug mode is acquired through `DRM_IOCTL_HL_DEBUG` before configuring trace/profiling components and should be released when finished.

## Dependencies

The header includes `<drm/drm.h>` and relies on DRM ioctl macros, fixed-width UAPI types, DRM command numbering, and Linux constants such as `BIT`, `SZ_1M`, `PAGE_SIZE`, and max integer constants from included UAPI chains. It is ABI-heavy and uses `__u64` pointer fields and unions to keep ioctl payloads stable across 32-bit and 64-bit userspace.

## Integration Points

- AI runtime libraries use the memory, CB, CS, and wait ioctls to schedule neural network work on Gaudi/Goya devices.
- Monitoring and management tools consume `HL_INFO_*` for status, utilization, power, clocks, reset counters, events, mappings, security attestation, and device signing state.
- dma-buf integration is exposed through `HL_MEM_OP_EXPORT_DMABUF_FD`.
- Eventfd registration and interrupt waits integrate userspace event loops with device notifications.
- Debug/profile tooling controls ETR, ETF, funnel, STM, BMON, and SPMU components through the debug ioctl after acquiring debug mode.
- Error-reporting structs integrate with runtime recovery paths after CS timeout, reset, RAZWI, page fault, firmware, or engine errors.

## Risks

- The header encodes multiple ASIC generations in one ABI; queue and engine IDs must be interpreted against the discovered device and scheduling mode.
- `hl_cs_chunk` is documented as fixed at 64 bytes for backward compatibility, so any layout drift is high risk.
- CS flags contain mutually exclusive modes and merged subcommands; invalid combinations must be rejected consistently.
- Several unions reinterpret the same fields based on flags or opcodes, making validation order critical.
- User pointers, sequence arrays, command chunks, and mapped host memory are passed as `__u64`; bounds, alignment, pinning limits, and compat handling are security-sensitive.
- Debug mode blocks other users and can be abused, so driver-side ownership and cleanup behavior matter.
- Error/event queries may return success with timestamp zero when no new event is available; userspace must not treat every successful ioctl as fresh data.
- Security attestation buffers are fixed-size and length-prefixed; length validation is necessary before parsing.

## Test/Build Signals

- ABI build tests should compile the header for 32-bit and 64-bit userspace and verify ioctl numbers, union sizes, `hl_cs_chunk` size, and command range constants.
- Info ioctl tests should cover every supported `HL_INFO_*` opcode, short output buffers, actual-size reporting, eventfd register/unregister, no-event timestamp-zero behavior, and device-generation-specific fields.
- Memory tests should cover alloc/free, host/device map/unmap, map-block restrictions, dma-buf export, timestamp allocation, invalid flags, hint handling, and page-size selection.
- CS tests should cover restore/execution chunks, max job counts, invalid queue IDs, staged submissions, signal/wait exclusivity, encapsulated signal reservation, custom timeouts, engine commands, and returned wait statuses.
- Wait tests should cover zero-timeout polling, timeout, abort/reset, interrupt waits, kernel CQ waits, timestamp registration, and multi-CS completion maps.
- Debug tests should validate exclusive debug mode, each debug opcode, malformed input/output sizes, and cleanup on process exit.
