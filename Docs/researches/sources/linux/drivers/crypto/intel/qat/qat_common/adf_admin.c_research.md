# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_admin.c

## Purpose
This file implements the shared firmware-admin mailbox layer. It allocates coherent DMA pages for admin requests and constants, serializes mailbox access with a mutex, sends synchronous admin commands to one or more AEs, and builds higher-level helpers for firmware init, counters, PM, RL, CNV stats, telemetry layout, and secure-version operations.

## Important APIs/Data Structures
Important structures are `adf_admin_comms` and the firmware admin request/response structs. Key APIs are `adf_put_admin_msg_sync()`, `adf_send_admin()`, `adf_send_admin_init()`, `adf_init_admin_pm()`, `adf_get_fw_timestamp()`, `adf_send_admin_rl_*()`, `adf_send_admin_tl_*()`, and `adf_send_admin_arb_*()`.

## Control Flow
Initialization allocates DMA buffers, copies the built-in constants table, programs the admin-message CSRs, and stores the mailbox base. Later helpers build small admin requests, choose an AE mask, send them synchronously, and decode the response. The secure-version path adds bounded retries on firmware `RETRY` status.

## Dependencies
It depends on DMA APIs, CSR access helpers, the config store for service-mode checks such as DCC, heartbeat state for heartbeat timer programming, and family hw-data for admin CSR offsets and admin-AE masks.

## Integration Points
This file is the common control plane used by startup, PM, RL, telemetry, CNV debugfs, clock measurement, and anti-rollback. Many higher-level features collapse down onto this one mailbox implementation.

## Risks
The main risks are mailbox serialization bottlenecks, timeouts, and reliance on family-provided AE masks/offsets. If hw-data is wrong, this file fails late with admin errors rather than earlier structural checks.

## Test/Build Signals
Signals are exported GPL symbols, mailbox timeout logs, capability-query failures, and successful admin init/PM/RL/TL operations. There are no self-tests.
