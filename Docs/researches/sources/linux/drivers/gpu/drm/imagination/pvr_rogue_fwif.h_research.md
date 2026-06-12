# Research: sources/linux/drivers/gpu/drm/imagination/pvr_rogue_fwif.h

## Purpose
This is the main Rogue firmware interface ABI header. It defines the shared host/firmware data structures for logging, trace buffers, hardware recovery, initialization, firmware contexts, kernel CCB commands, firmware CCB commands, client CCB headers, compatibility checks, runtime configuration, GPU utilization, freelists, render-target data, and sync checkpoint states.

## Important APIs/Data Structures
- Trace and logging: `ROGUE_FWIF_LOG_TYPE_*`, `struct rogue_fwif_tracebuf`, `struct rogue_fwif_tracebuf_space`, `struct rogue_fw_fault_info`, and `struct rogue_fwif_file_info_buf`.
- Shared system/OS data: `struct rogue_fwif_sysdata`, `struct rogue_fwif_osdata`, connection-state enums, and `struct rogue_fwif_connection_ctl`.
- HWR reporting: `enum rogue_hwrtype`, `struct rogue_hwrinfo`, `struct rogue_fwif_hwrinfobuf`, and per-DM recovery flags.
- Context state: `struct rogue_fwif_fwmemcontext`, `struct rogue_fwif_fwcommoncontext`, `struct rogue_fwif_fwrendercontext`, `struct rogue_fwif_fwcomputecontext`, `struct rogue_fwif_fwtdmcontext`, and `struct rogue_fwif_fwtransfercontext`.
- Host-to-FW KCCB ABI: `enum rogue_fwif_kccb_cmd_type`, `struct rogue_fwif_kccb_cmd`, and its union payloads for kicks, MMU cache invalidation, breakpoint control, SLC flush/invalidate, cleanup, power, HWPerf, PDVFS, register config, and OS state changes.
- FW-to-host FWCCB ABI: `enum rogue_fwif_fwccb_cmd_type`, `struct rogue_fwif_fwccb_cmd`, and payloads for backing requests, freelist growth, reconstruction, context reset notifications, stats updates, clock changes, GPU restart, and firmware page faults.
- Client CCB command ABI: `ROGUE_FWIF_CCB_CMD_TYPE_*`, `struct rogue_fwif_ccb_cmd_header`, and workload estimation fields.
- Initialization and runtime: `struct rogue_fwif_compchecks`, `struct rogue_fwif_osinit`, `struct rogue_fwif_sysinit`, `struct rogue_fwif_runtime_cfg`, `struct rogue_hwperf_bvnc`, and `struct rogue_fwif_gpu_util_fwcb`.
- Render memory state: `struct rogue_fwif_freelist`, `struct rogue_fwif_rta_ctl`, `struct rogue_fwif_hwrtdata_common`, and `struct rogue_fwif_hwrtdata`.

## Control Flow
The header describes message flow rather than implementing it:
1. Host initializes shared firmware memory using `rogue_fwif_sysinit`, per-OS `rogue_fwif_osinit`, compatibility checks, runtime config, trace buffers, HWR buffers, and GPU utilization buffers.
2. Host submits work or management requests through KCCB packets described by `struct rogue_fwif_kccb_cmd`.
3. Client CCB entries use `struct rogue_fwif_ccb_cmd_header` and task command type macros to identify geometry, fragment, compute, transfer, fence, update, timestamp, abort, priority, and padding commands.
4. Firmware reports asynchronous events to the host through FWCCB packets described by `struct rogue_fwif_fwccb_cmd`.
5. Firmware and host share status through sysdata/osdata fields, HWR logs, cleanup counters, freelist state, HWRT data, and sync checkpoint values.

## Dependencies
The header includes Linux type, compiler, bits, kernel, and build assertion headers. It depends on `pvr_rogue_defs.h`, `pvr_rogue_fwif_common.h`, and `pvr_rogue_fwif_shared.h`, then includes `pvr_rogue_fwif_check.h` at the end to validate layout. It uses `aligned_u64`, `__aligned`, `BIT()`, `ALIGN()`, `static_assert`, and firmware/shared DM constants from those dependencies.

## Integration Points
This file is the central contract between kernel driver, userspace-facing command preparation, and firmware. It integrates with the client command definitions in `pvr_rogue_fwif_client.h`, shared queue and synchronization definitions in `pvr_rogue_fwif_shared.h`, compatibility enumerations in `pvr_rogue_fwif_dev_info.h`, and hardware constants in `pvr_rogue_defs.h`. Any code that allocates firmware memory, rings CCBs, parses FWCCB events, dumps HWR state, or reports GPU utilization must match these layouts exactly.

## Risks
- This is an ABI header. Field order, alignment, enum values, command IDs, and sizes must remain compatible with firmware binaries.
- Several command enums use a magic high word for corruption detection. Adding command IDs without preserving the magic and guest/native boundary can break firmware dispatch or virtualization isolation.
- Flexible or runtime-sized state, such as `frag_reg_isp_store[]`, depends on external allocation sizing even though the base struct has static layout checks.
- `ROGUE_FWIF_GPU_UTIL_GET_TIME()` and `ROGUE_FWIF_GPU_UTIL_GET_STATE()` are written as `((word)(&MASK))`, which appears to rely on a missing bitwise operator if these macros are compiled in use.
- HWR, power, PDVFS, and MMU cache commands can affect global GPU state; malformed payloads have a large blast radius.

## Test/Build Signals
- `PVR_FW_STRUCT_SIZE_ASSERT()` and the included `pvr_rogue_fwif_check.h` provide compile-time layout validation for key ABI structs.
- A kernel build catches syntax, type, include-order, and static assertion failures.
- Firmware boot, KCCB/FWCCB command exchange, HWR injection, MMU invalidation, context switching, freelist growth, HWPerf, PDVFS, and GPU utilization tests are the meaningful runtime signals.
