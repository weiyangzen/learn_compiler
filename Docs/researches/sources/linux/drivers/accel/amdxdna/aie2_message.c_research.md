# Research: sources/linux/drivers/accel/amdxdna/aie2_message.c

## Purpose
This file implements the AIE2 firmware mailbox protocol used by the AMD XDNA driver. It covers management commands, hardware-context creation/destruction, telemetry/status queries, CU configuration, execution request encoding, command-list submission, BO synchronization, debug-buffer registration, and app-health retrieval.

## Important APIs/data structures
- Management helpers: `aie2_send_mgmt_msg_wait()`, `aie2_suspend_fw()`, `aie2_resume_fw()`, `aie2_set_runtime_cfg()`, `aie2_get_runtime_cfg()`, `aie2_assign_mgmt_pasid()`.
- Query/context APIs: `aie2_query_aie_version()`, `aie2_query_aie_metadata()`, `aie2_query_firmware_version()`, `aie2_create_context()`, `aie2_destroy_context()`, `aie2_query_status()`, `aie2_query_telemetry()`, `aie2_query_app_health()`.
- Buffer helpers: `aie2_alloc_msg_buffer()` / `aie2_free_msg_buffer()`.
- Execution ops tables: `legacy_exec_message_ops` and `npu_exec_message_ops` implementing `struct aie2_exec_msg_ops`.
- Submission paths: `aie2_execbuf()`, `aie2_cmdlist_multi_execbuf()`, `aie2_cmdlist_single_execbuf()`, `aie2_sync_bo()`, `aie2_config_debug_bo()`.

## Control flow
The management path uses `aie2_send_mgmt_msg_wait()` to synchronously send a mailbox message on the management channel, destroy the channel on timeout, and convert non-success firmware statuses into `-EINVAL`. Context creation builds a `create_ctx_req`, sends it, records the returned firmware context ID, optionally enables force-preempt runtime config, translates returned queue addresses into mailbox channel resources, allocates a channel, and starts it against the assigned MSI-X vector. Query commands follow a common pattern: allocate DMA-visible buffers when needed, flush for device access, send a management message, validate returned sizes, and copy results to kernel or user buffers. Execution setup is split between protocol variants: legacy mode emits either single execute-buffer or chain-exec messages for CU/DPU commands, while NPU-command mode uses richer `cmd_chain_slot_npu` encodings for partial ELF, preempt, and ELF execution. `aie2_msg_init()` selects the appropriate ops table according to device features, and the submission helpers serialize commands into device-visible BOs before sending mailbox messages on per-context channels.

## Dependencies
- Internal mailbox abstractions from `amdxdna_mailbox.h` and helper macros from `amdxdna_mailbox_helper.h`.
- Firmware protocol definitions from `aie2_msg_priv.h`.
- DRM/GEM helpers for looking up BOs, flushing memory, and copying data to user space.
- Device/IOMMU helpers for DMA or IOVA-backed message-buffer allocation.

## Integration points
- Supplies most of the firmware-facing services consumed by `aie2_ctx.c` and `aie2_error.c`.
- Couples management-channel operations to device bring-up, context lifecycle, async events, and timeout recovery.
- Directly interprets command BO payloads produced elsewhere in the driver and maps them into firmware protocol messages.

## Risks
- This file is a protocol choke point: any firmware ABI drift in opcodes, structs, or status meanings can break multiple driver features at once.
- Timeout handling destroys the management channel, so callers must tolerate loss of firmware communication and rebuild state correctly.
- Command-list encoding is feature-sensitive and supports multiple command shapes; size/accounting bugs could corrupt the device command buffer or mis-submit work.
- Several paths rely on user-copy and DMA buffer sizing checks, making boundary validation essential.

## Test/build signals
- Feature flags (`AIE2_NPU_COMMAND`, `AIE2_PREEMPT`, `AIE2_APP_HEALTH`, etc.) visibly gate protocol branches, so capability-matrix testing is important.
- The code contains many explicit `-EINVAL`, `-EOPNOTSUPP`, `-ENODEV`, and `-EFAULT` exits, indicating the expected failure modes to exercise.
- Successful full-driver build requires matching definitions from the adjacent mailbox, GEM, PCI, and device-info sources listed in `amdxdna-y`.
