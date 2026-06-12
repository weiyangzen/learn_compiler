# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_dmub_srv.c

## Purpose

`dc_dmub_srv.c` implements the DC-side DMUB service wrapper. It allocates/destroys `dc_dmub_srv`, queues commands through DMUB register or framebuffer inboxes, waits for firmware completion, collects diagnostics on failures, wraps command execution with idle-power wake/reallow logic, and builds many feature-specific DMCUB commands for FAMS, SubVP, FAMS2, cursor offload, IPS, LSDMA, boot-time CRC, and power-state coordination.

## Important APIs/Data Structures

- Lifecycle: `dc_dmub_srv_create()`, `dc_dmub_srv_destroy()`, and local construction/failure helpers.
- Command transport: `dc_dmub_srv_wait_for_pending()`, inbox0 ack/send helpers, register and framebuffer queue executors, `dc_dmub_srv_cmd_list_queue_execute()`, `dc_dmub_srv_wait_for_idle()`, `dc_dmub_srv_cmd_run()`, `dc_dmub_srv_cmd_run_list()`, `dc_wake_and_execute_dmub_cmd_list()`, and GPINT wrappers.
- Boot/status/diagnostics: `dc_dmub_srv_optimized_init_done()`, `dc_dmub_srv_is_restore_required()`, `dc_dmub_srv_get_dmub_outbox0_msg()`, `dc_dmub_srv_get_diagnostic_data()`, `dc_dmub_srv_log_diagnostic_data()`, and `dc_dmub_srv_log_preos_dmcub_info()`.
- Display firmware features: DRR update/manual trigger, FAMS P-state delegation, SubVP command setup, FAMS2 config/DRR/passthrough flip, visual confirm color, DPIA trace, and saved SubVP surface address.
- Cursor features: PSR/Replay cursor update payload builders, `dc_send_update_cursor_info_to_dmu()`, cursor offload init/control/program, and enable query.
- Power/idle: DMUB hardware power query, idle notification, low-power exit, DC power-state notify, missing-detect check, idle optimization apply, and hardware release.
- IPS/LSDMA: residency start/query and LSDMA init/copy/fill/register-write helpers.

## Control Flow

Command submission starts by choosing the DMUB inbox interface. Register-command mode waits for idle before each command and executes one command at a time. Framebuffer-command mode queues commands into inbox1, executes and waits for free space when the ring is full, then starts execution. `dc_dmub_srv_wait_for_idle()` optionally waits for completion and copies a reply back for `DM_DMUB_WAIT_TYPE_WAIT_WITH_REPLY`.

The wake wrappers check `dc_dmub_srv->idle_allowed`; if set, they call `dc_dmub_srv_apply_idle_power_optimizations(..., false)` before sending the command, then reallow idle after successful submission when no nested idle exit is in progress and debug policy permits it. GPINT execution follows the same wake/reallow pattern but sends `dmub_srv_send_gpint_command()` and optionally reads a response.

Feature flows build `union dmub_rb_cmd` payloads with DMUB type/subtype/payload-size headers and send them through the wake wrapper or direct DM execution. SubVP setup scans pipe context state, identifies SubVP and VBLANK/DRR pipes, calculates timing windows in microseconds/lines, stores watermark cache values, and submits a firmware-assisted MCLK switch command. FAMS2 setup chooses ring-buffer or indirect-buffer configuration based on `dc->debug.fams_version.major`.

Idle entry sends an idle-opt notify command and writes shared IPS driver allow bits based on `dc->config.disable_ips`, RCG, and VPB policy. Idle exit clears driver signals, calls PMFW low-power exit through the clock manager when needed, waits for IPS commit bits to clear, verifies DMUB hardware power-up, synchronizes inboxes, and notifies DMCUB that idle is no longer allowed.

## Dependencies

- Includes `dm_services.h`, `dc.h`, `dc_dmub_srv.h`, `dmub_srv.h`, `dm_helpers.h`, `dc_hw_types.h`, `core_types.h`, `conversion.h`, `cursor_reg_cache.h`, `resource.h`, `clk_mgr.h`, `dc_state_priv.h`, and `dc_plane_priv.h`.
- Depends heavily on `struct dmub_srv`, `union dmub_rb_cmd`, DMUB command headers/subtypes, DMUB shared-state IPS memory, DM helper callbacks, resource/pipe helpers, clock-manager callbacks, and DML/DC state fields.
- Uses kernel-style memory, logging, timing, and delay helpers such as `memset`, `memcpy`, `div64_u64`, `udelay`, `ASSERT`, `BREAK_TO_DEBUGGER`, and DC logging macros.

## Integration Points

This file sits between DC feature code and DMCUB firmware. Public `dc_wake_and_execute_dmub_cmd*()` wrappers are used by display paths that need firmware commands while respecting idle power. FAMS/SubVP/FAMS2 integrate bandwidth and pipe-state calculations with firmware-assisted memory-clock switching. Cursor paths integrate HUBP/DPP cursor register cache data with PSR/Replay and cursor-offload firmware. IPS functions coordinate low-power state with DMCUB shared memory and PMFW via the clock manager. LSDMA helpers expose firmware-backed memory copy/fill/register operations.

Diagnostic paths integrate with timeout recovery: command failures log DMUB scratch, PC snapshots, inbox/outbox pointers, fault addresses, and power/reset state, and can call `dm_helpers_dmu_timeout()` when recovery is enabled.

## Risks

- Timeout handling can loop indefinitely when `dc->debug.disable_timeout` is set.
- Some feature helpers use direct `dm_execute_dmub_cmd*()` instead of wake wrappers; these paths must only run when hardware is known awake or as part of wake/idle sequencing.
- `dc_dmub_srv_get_pipes_for_stream()` assigns `pipes = i` rather than accumulating a mask, which may be intentional firmware encoding or may only return the last matching pipe.
- SubVP and FAMS2 command builders rely on pipe topology, phantom-stream pairing, DML bandwidth fields, and timing math; missing streams or unexpected topology can leave partial command data.
- Idle-power code polls shared-state commit bits with `udelay()` loops and assumes firmware will eventually clear them.
- Many command builders do little local validation of addresses, byte counts, bitfield ranges, or firmware feature compatibility.
- IPS query returns false when command submission fails or when `ret_status == 0`; this convention depends on firmware using nonzero status to mean data was returned.

## Test/Build Signals

Build coverage should include DMUB service, DC core, resource, clock-manager, and firmware command headers. Runtime validation should cover both register and framebuffer inbox command paths, queue-full handling, wait-with-reply copies, GPINT responses, timeout diagnostic logging, optimized-init/restore status, SubVP and FAMS/FAMS2 command payloads for representative pipe topologies, cursor update/offload gating, idle entry/exit under IPS policy variants, power-state D0/D3 notification, IPS residency query buffers, LSDMA copy/fill commands, boot-time CRC init, and hardware release/pre-OS logging paths.
