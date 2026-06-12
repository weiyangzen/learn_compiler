# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_devlink.c

## Purpose
`qed_devlink.c` integrates the `qed` driver with Linux devlink. It registers a devlink instance, exposes firmware and board identity information, provides a runtime `iwarp_cmt` devlink parameter, creates a firmware fatal health reporter, dumps QED debug data for health reports, and invokes device recovery when devlink requests reporter recovery.

## Important APIs/Data Structures
- Public entry points: `qed_devlink_register`, `qed_devlink_unregister`, `qed_fw_reporters_create`, `qed_fw_reporters_destroy`, and `qed_report_fatal_error`.
- `enum qed_devlink_param_id` defines the driver-specific parameter ID `QED_DEVLINK_PARAM_ID_IWARP_CMT` after `DEVLINK_PARAM_GENERIC_ID_MAX`.
- `struct qed_fw_fatal_ctx` carries `enum qed_hw_err_type` into a health-report dump after a fatal event.
- `qed_fw_fatal_reporter_ops` provides devlink health callbacks named `fw_fatal`, with dump and recover handlers and a zero graceful period.
- `qed_devlink_params` registers runtime bool parameter `iwarp_cmt`, backed by `cdev->iwarp_cmt`.
- `qed_dl_ops` currently supplies `.info_get = qed_devlink_info_get`.

## Control Flow
- `qed_devlink_register` allocates a devlink object with private `struct qed_devlink`, stores `cdev`, registers driver parameters, initializes `cdev->iwarp_cmt` to false, creates firmware health reporters, registers the devlink instance, and returns it.
- `qed_devlink_unregister` unregisters devlink, destroys the firmware reporter, unregisters parameters, and frees the devlink object.
- `qed_report_fatal_error` looks up the private devlink context and calls `devlink_health_report` on the firmware reporter when it exists.
- `qed_fw_fatal_reporter_dump` sets `cdev->print_dbg_data` when invoked with fatal context, allocates a vmalloc buffer sized by `qed_dbg_all_data_size`, gathers data through `qed_dbg_all_data`, attaches it to the devlink message as `dump_data`, and frees the buffer.
- `qed_fw_fatal_reporter_recover` calls `qed_recovery_process` for the owning `qed_dev`.
- `qed_devlink_info_get` publishes the board serial from `hwfns[0].hw_info.part_num`, stored management firmware version, and running application firmware version.

## Dependencies
- Includes Linux kernel, QED public interface, vmalloc, `qed.h`, and `qed_devlink.h`.
- Depends on devlink core APIs for allocation, registration, parameters, health reporters, info requests, and binary fmsg emission.
- Calls QED debug and recovery helpers: `qed_dbg_all_data_size`, `qed_dbg_all_data`, and `qed_recovery_process`.
- Reads version and board fields from `struct qed_dev`, `struct qed_dev_info`, and hwfn hardware information populated by device preparation.

## Integration Points
- Probe code registers this devlink object after a `qed_dev` exists; remove code must call `qed_devlink_unregister`.
- Hardware error paths can call `qed_report_fatal_error` to surface firmware fatal events through devlink health.
- RDMA/iWARP policy reads `cdev->iwarp_cmt`, which users can change at runtime via the devlink parameter.
- Devlink info output depends on hardware/NVM/MFW discovery performed by the core device layer.

## Risks
- `qed_fw_fatal_reporter_dump` allocates a debug buffer whose size comes from the device debug subsystem; oversized dumps can fail with `-ENOMEM`.
- `cdev->print_dbg_data` is set based on fatal context but is not restored in this function, so callers rely on broader debug/recovery semantics.
- Health report creation failure is downgraded to a notice and leaves `fw_reporter` null; later fatal reports become no-ops.
- `iwarp_cmt` is a runtime bool with no validation callback, so interactions with already-initialized RDMA state must be handled by consumers.
- `qed_devlink_register` calls `devlink_free` on parameter-registration failure but does not have a separate devlink unregister step because registration has not happened yet.

## Test/Build Signals
- Build with devlink support and current devlink health/info callback signatures.
- Runtime tests should verify `devlink dev info` reports board serial when available plus stored management firmware and running application firmware versions.
- Parameter tests should read and set `iwarp_cmt` and confirm `cdev->iwarp_cmt` reflects the value.
- Health tests should trigger or simulate `qed_report_fatal_error`, request a dump, and verify `dump_data` is present or memory failures are reported cleanly.
- Recovery tests should invoke the health reporter recover path and confirm `qed_recovery_process` is reached.
