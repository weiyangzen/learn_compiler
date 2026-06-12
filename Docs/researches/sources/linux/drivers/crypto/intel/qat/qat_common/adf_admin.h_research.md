# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_admin.h

## Purpose
This header declares the common firmware-admin API. It exposes mailbox lifecycle hooks plus higher-level helpers for firmware init, counters, PM, heartbeat, RL, telemetry-layout start/stop, timestamp reads, PM info, CNV stats, and anti-rollback SVN query/commit operations.

## Important APIs/Data Structures
The important APIs are `adf_init_admin_comms()`, `adf_exit_admin_comms()`, `adf_send_admin_init()`, `adf_get_ae_fw_counters()`, `adf_init_admin_pm()`, `adf_send_admin_rl_*()`, `adf_send_admin_tl_*()`, and `adf_send_admin_arb_*()`.

## Control Flow
There is no runtime flow in the header. It simply defines the admin command surface implemented by `adf_admin.c` and consumed by hw-data, PM, RL, telemetry, heartbeat, and anti-rollback code.

## Dependencies
It depends on the firmware admin request/response definitions from `icp_qat_fw_init_admin.h`.

## Integration Points
It is the public firmware-control interface shared across the common layer and family-specific startup code.

## Risks
The risk is interface sprawl: many unrelated subsystems depend on this one command channel, so semantic changes here can affect startup, observability, and security features together.

## Test/Build Signals
Signals are successful inclusion and symbol resolution across the common module. There are no tests in the header.
