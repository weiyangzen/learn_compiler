# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/dmub_srv.h

## Purpose

This header defines the standalone DMUB service interface for AMD display DMCUB firmware interaction. It documents service lifecycle, memory-region setup, hardware initialization, framebuffer and register inbox command submission, GPINT commands, diagnostics, notifications, firmware metadata, and ASIC-specific callback hooks.

## Important APIs/Data Structures

- Status and identity enums include `enum dmub_status`, `enum dmub_asic`, `enum dmub_window_id`, `enum dmub_notification_type`, `enum dmub_memory_access_type`, `enum dmub_srv_power_state_type`, and `enum dmub_inbox_cmd_interface_type`.
- Memory layout structures include `struct dmub_region`, `struct dmub_window`, `struct dmub_fb`, `struct dmub_srv_region_params`, `struct dmub_srv_region_info`, `struct dmub_srv_memory_params`, `struct dmub_srv_fb_info`, and `struct dmub_soc_fb_info`.
- Hardware init structures include `struct dmub_srv_hw_params`, `struct dmub_srv_create_params`, and the callback tables `struct dmub_srv_base_funcs` and `struct dmub_srv_hw_funcs`.
- Runtime state is stored in `struct dmub_srv`, including ASIC identity, firmware version, callback tables, inbox/outbox ring buffers, framebuffer handles, firmware/shared-state pointers, power state, diagnostics, and pre-OS info.
- Diagnostics and notification data use `struct dmub_timeout_info`, `struct dmub_diagnostic_data`, `struct dmub_preos_info`, `struct dmub_srv_inbox`, and `struct dmub_notification`.
- Public APIs cover create/destroy, region and memory calculation, hardware init/reset, command queue/execute, wait helpers, GPINT, inbox0, register inbox, diagnostics, pre-OS info, and raw firmware metadata parsing.

## Control Flow

- The documented lifecycle is `dmub_srv_create()`, `dmub_srv_has_hw_support()`, `dmub_srv_calc_region_info()`, and `dmub_srv_hw_init()`, followed by command submission and eventual `dmub_srv_destroy()`.
- Region calculation determines cache-window and framebuffer requirements before the caller allocates memory and asks the service to map it into `dmub_fb` entries.
- Hardware init uses `struct dmub_srv_hw_params` and `struct dmub_srv_hw_funcs` to reset, configure cache windows/mailboxes, load firmware sections, and prepare command submission.
- Framebuffer commands are queued with `dmub_srv_fb_cmd_queue()` and kicked with `dmub_srv_fb_cmd_execute()`. Wait helpers observe pending, idle, inbox-free, PHY-init, autoload, and hardware-power-up conditions.
- GPINT and INBOX0 paths provide alternate command channels with explicit ACK/response helpers.
- Register inbox APIs execute a command through register mailboxes and copy response data back through `dmub_srv_cmd_get_response()`.
- Power state is tracked so D3 can prevent inappropriate DMUB messaging.

## Dependencies

- Includes `inc/dmub_cmd.h` for firmware command packets, ring-buffer types, boot status/options, feature caps, shared state, and many DMUB protocol structures.
- Includes `dc/dc_types.h` for display core types such as `struct dc_plane_address` and `struct dc_context`.
- Uses forward-declared register tables and trace-buffer entry structures implemented outside this header.
- The service depends on caller-provided `reg_read` and `reg_write` functions through `struct dmub_srv_base_funcs`.

## Integration Points

- Display driver code creates and owns `struct dmub_srv`, supplies register access callbacks, allocates backing memory, and calls this API to initialize and communicate with DMCUB firmware.
- ASIC-specific backend code plugs in through `struct dmub_srv_hw_funcs`, which abstracts register offsets, window setup, inbox/outbox access, GPINT, diagnostics, and register-mailbox operations.
- Firmware command integration is through `union dmub_rb_cmd`, `union dmub_gpint_data_register`, `union dmub_inbox0_data_register`, and firmware metadata structs from `dmub_cmd.h`.
- Outbox and notification handling integrates with `dmub_srv_stat.h`, which is explicitly designed for limited lockless access to `outbox1_rb`.
- Diagnostic and pre-OS helpers expose firmware state to logging, crash analysis, and boot transition code.

## Risks

- The header states the interface is not thread-safe; callers must synchronize all access except for explicitly constrained stat paths.
- Hardware callback pointers are numerous and optional in practice. Missing callbacks can turn into `DMUB_STATUS_INVALID` or unsupported behavior depending on implementation.
- Memory-region setup requires strict alignment and correct framebuffer/GART address pairing. Bad region data can break firmware loading or command buffers.
- Power-state handling is critical: sending messages while tracked as D3 can fail or hang hardware paths.
- Ring-buffer and inbox state is shared with firmware. Incorrect write/read pointer handling can cause queue full, timeout, or lost response conditions.
- `struct dmub_srv` exposes many private fields in the public header, so external code can accidentally rely on internal layout.

## Test/Build Signals

- Build signal: this header must compile with `dmub_cmd.h` and `dc_types.h`, and all public prototypes must match their implementations.
- Lifecycle signal: integration tests should cover create, support query, region calculation, memory calculation, hardware init, command queue/execute, idle wait, reset, and destroy.
- Command signal: test both framebuffer inbox and register inbox paths when supported by the ASIC/backend configuration.
- Timeout signal: wait helpers should be tested for success and timeout, and timeout diagnostics should preserve the first timed-out command.
- Firmware signal: metadata parsing should be validated with firmware images with and without meta info and with custom PSP footer sizes.
