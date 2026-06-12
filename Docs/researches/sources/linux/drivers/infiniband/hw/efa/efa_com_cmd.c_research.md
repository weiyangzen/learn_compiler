# Research: sources/linux/drivers/infiniband/hw/efa/efa_com_cmd.c

## Purpose
This file implements the EFA communication command helpers that translate driver-level requests into EFA admin queue commands. It covers QP, CQ, MR, AH, PD, UAR, feature, AENQ, hardware-hint, and statistics operations by filling admin command descriptors, submitting them through `efa_com_cmd_exec()`, and unpacking completion responses into smaller `efa_com_*` result structures.

## Important APIs/Data Structures
- Public command helpers include `efa_com_create_qp()`, `efa_com_modify_qp()`, `efa_com_query_qp()`, `efa_com_destroy_qp()`, `efa_com_create_cq()`, `efa_com_destroy_cq()`, `efa_com_register_mr()`, `efa_com_dereg_mr()`, `efa_com_create_ah()`, `efa_com_destroy_ah()`, `efa_com_alloc_pd()`, `efa_com_dealloc_pd()`, `efa_com_alloc_uar()`, `efa_com_dealloc_uar()`, and `efa_com_get_stats()`.
- Feature helpers are `efa_com_check_supported_feature_id()`, `efa_com_get_feature_ex()`, `efa_com_set_feature_ex()`, and `efa_com_set_aenq_config()`.
- Admin command and response structs come from the EFA admin ABI, while the outward-facing parameter/result structs are declared in `efa_com_cmd.h`.
- `EFA_SET()` and `EFA_GET()` are used to pack and unpack bitfields such as QP flags, CQ capabilities, MR page size, validity bits, and stat selectors.

## Control Flow
Most functions allocate a zeroed admin command on the stack, set `aq_common_desc` or `aq_common_descriptor.opcode`, copy validated caller parameters into the command body, call `efa_com_cmd_exec()` on `edev->aq`, then translate response fields into the caller result. Error paths log with `ibdev_err_ratelimited()` and return the admin queue error unchanged.

Feature discovery is staged. `efa_com_get_device_attr()` first retrieves `EFA_ADMIN_DEVICE_ATTR`, stores `edev->supported_features`, then retrieves queue, network, optional queue-attr-2, and optional event-queue attributes. Set-feature paths first verify advertised support before submitting commands, except that device attributes are treated as always supported.

## Dependencies
- Depends on `efa_com.h` for `struct efa_com_dev`, admin queue state, `efa_com_cmd_exec()`, and DMA address helpers.
- Depends on `efa_com_cmd.h` for driver-facing command parameter/result types.
- Depends on EFA admin definitions for opcodes, feature IDs, command layouts, response layouts, and bit masks.
- Uses Linux RDMA logging through `edev->efa_dev`.

## Integration Points
- `efa_main.c` uses device attribute, hardware hint, AENQ, and host-management-related command paths during probe and registration.
- `efa_verbs.c` uses QP/CQ/PD/UAR/AH/MR/stat command wrappers to implement RDMA core verbs.
- Admin queue statistics are later exposed through EFA hardware stats.

## Risks
- Field packing must match the device ABI exactly; opcode or mask drift can create hard-to-debug firmware command failures.
- `efa_com_get_device_attr()` updates `edev->supported_features`, so callers must not use optional features before this function succeeds.
- MR registration has two PBL modes. Incorrect `CTRL_DATA` or `CTRL_DATA_INDIRECT` flags can cause the device to interpret the PBL incorrectly.
- Stats switch cases do not have a default error path; unsupported stat types rely on device-side rejection or leave the result untouched.

## Test/Build Signals
- Build coverage requires the EFA driver and generated/admin ABI headers to compile together.
- Runtime validation comes from successful PCI probe, successful `ib_register_device()`, and functioning verbs operations that call these helpers.
- Failure signals include ratelimited logs such as failed QP/CQ/MR creation, feature query failure, unsupported AENQ groups, or admin command timeouts surfaced by `efa_com_cmd_exec()`.
