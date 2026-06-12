# Research: sources/linux/drivers/accel/habanalabs/common/habanalabs_ioctl.c

## Purpose
This file implements the Habanalabs info/debug ioctl layer. It translates user ABI requests into device queries, firmware messages, eventfd registration, and coresight/debug operations, while enforcing device-state checks and copying structured results between kernel and user space.

## Important APIs and data structures
`hl_info_ioctl` is the DRM compute-device entry point for `DRM_IOCTL_HL_INFO`. `hl_info_ioctl_control` reuses most of the same dispatcher for the control-device path while blocking event notification operations.

`hl_debug_ioctl` is the DRM compute-device entry point for debug operations, especially coresight configuration and debug-mode toggling.

`_hl_info_ioctl` is the central opcode dispatcher. It splits requests into two classes: opcodes that are allowed even when the device is disabled/in reset, and opcodes that require `hl_device_operational`.

`_hl_ioctl` is the generic control-device ioctl marshalling helper. It validates ioctl numbers against the internal descriptor table, allocates stack or heap scratch storage, performs `copy_from_user`/`copy_to_user`, and invokes the selected handler.

The file manipulates many ABI structs such as `struct hl_info_args`, `struct hl_debug_args`, `struct hl_info_hw_ip_info`, `struct hl_info_clk_rate`, `struct hl_info_sec_attest`, `struct hl_info_signed`, and error/event payloads captured in `hdev->captured_err_info`.

`hl_debug_struct_size[]` constrains per-debug-op input buffer sizing for user-provided coresight payloads.

## Control flow
For compute-device info ioctls, DRM dispatch reaches `hl_info_ioctl`, which forwards directly to `_hl_info_ioctl`. The dispatcher first rejects nonzero padding, then services "always available" information like HW IP info, status, reset counters, aggregated counters, captured error snapshots, and eventfd unregister paths without requiring the device to be operational.

All other info opcodes are blocked unless `hl_device_operational` succeeds. Once operational, `_hl_info_ioctl` routes each opcode to a helper: firmware clock/power/PCI/energy queries, idle/device-utilization checks, sync-manager limits, engine status dumps, secure attestation, signed device info, and a generic firmware passthrough buffer exchange.

Compute-device debug ioctls enter `hl_debug_ioctl`. It first requires an operational device. Coresight-oriented ops then additionally require `hdev->in_debug`; the code clamps the user input size to `hl_debug_struct_size[op]`, copies optional input/output buffers, calls `asic_funcs->debug_coresight`, and copies results back out.

Control-device ioctls enter `hl_ioctl_control`, which currently accepts only `DRM_IOCTL_HL_INFO`. It resolves the descriptor from `hl_ioctls_control[]` and passes through `_hl_ioctl` for generic ioctl framing.

## Dependencies
This file depends on the user ABI from `uapi/drm/habanalabs_accel.h`, on core state in `struct hl_device`/`struct hl_fpriv`, and on many firmware-facing helpers such as `hl_fw_get_clk_rate`, `hl_fw_cpucp_pci_counters_get`, `hl_fw_cpucp_total_energy_get`, `hl_fw_cpucp_pll_info_get`, `hl_fw_cpucp_power_get`, `hl_fw_get_sec_attest_info`, `hl_fw_get_dev_info_signed`, and `hl_fw_send_generic_request`.

It also depends heavily on `hdev->asic_funcs` for device-id lookup, idle checks, device time, event statistics, and coresight debug operations.

Kernel subsystem dependencies include `copy_to_user`, `copy_from_user`, `eventfd_ctx_fdget`, `eventfd_ctx_put`, `vmalloc`, and the Linux ioctl encoding macros.

## Integration points
The file is the public query/debug front door for userspace tools. It integrates with:

- Device lifecycle state from `habanalabs_drv.c` via `hl_device_operational`.
- Error capture paths that populate `hdev->captured_err_info`.
- Firmware and CPUCP messaging used by hwmon, telemetry, secure-attestation, and generic firmware requests.
- The control-device char node, which uses `_hl_ioctl` instead of DRM’s direct ioctl machinery.

## Risks
This file is ABI-sensitive. Any struct size mismatch, copy direction mistake, or opcode routing change can break userspace compatibility immediately.

The split between info opcodes allowed during reset and opcodes requiring operational state is subtle; misclassification would either hide diagnostic information during failures or allow unsafe firmware interactions while the device is unavailable.

`send_fw_generic_request` allocates DMA-accessible buffers and conditionally copies user input into them. Size validation exists, but this path remains high risk because it is a generic passthrough with firmware-defined semantics.

`hl_debug_ioctl` trusts the opcode-indexed `hl_debug_struct_size` table to cap user input. A stale table relative to the ABI would create truncation or overread risks.

## Test and build signals
This file exports the primary info/debug ioctl handlers, so build success depends on consistent ABI definitions and helper prototypes across the driver.

Runtime signals include explicit logs for invalid requests, bad padding, failed user copies, firmware request failures, and debug-mode rejections.

Functional testing should cover:

- Info queries on operational and non-operational devices.
- Eventfd register/unregister behavior.
- Secure attestation and signed-info fetches.
- Control-device ioctl routing through `hl_ioctl_control`.
- Debug op rejection when `hdev->in_debug` is false.
