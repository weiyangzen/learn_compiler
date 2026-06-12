# Research: sources/linux/drivers/crypto/intel/qat/qat_common/icp_qat_fw_init_admin.h

## Purpose
Defines the firmware initialization and administration protocol used for device bring-up, capability discovery, heartbeat, rate limiting, telemetry, power management, and assorted admin commands.

## Important APIs/data structures
Important enums are `enum icp_qat_fw_init_admin_cmd_id` and `enum icp_qat_fw_init_admin_resp_status`. The request/response wire formats are `struct icp_qat_fw_init_admin_req` and `struct icp_qat_fw_init_admin_resp`. Supporting payload structures include `struct icp_qat_fw_init_admin_tl_rp_indexes`, `struct icp_qat_fw_init_admin_slice_cnt`, `struct icp_qat_fw_init_admin_sla_config_params`, and `struct icp_qat_fw_init_admin_pm_info`.

## Control flow
This file does not execute logic itself. It defines a command/response multiplexing scheme where the `cmd_id` selects a union view of the request payload and the response reuses union fields to return firmware versions, counters, compression/crypto capabilities, timestamp or heartbeat results, PM telemetry, and SVN state.

## Dependencies
Depends on the common firmware header for base integer and status definitions.

## Integration points
Used by initialization and admin-path code outside this file set to negotiate firmware capabilities and monitor device state. Capability bits reported here influence which algorithm families later register in files like `qat_comp_algs.c`.

## Risks
The request and response unions are compact but easy to misinterpret if callers do not branch on the exact `cmd_id`. Power-management and rate-limit subcommands also carry device policy implications, so stale assumptions about field meaning would be high impact.

## Test/build signals
Build success is straightforward because this is a header-only protocol definition. Runtime signals include successful capability queries, heartbeat exchanges, and sensible admin status codes instead of `FAIL`, `RETRY`, or `UNSUPPORTED`.
