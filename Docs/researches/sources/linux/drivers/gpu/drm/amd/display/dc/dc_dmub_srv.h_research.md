# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_dmub_srv.h

## Purpose

`dc_dmub_srv.h` declares the Display Core wrapper around the DMUB service. It defines the state DC keeps for DMUB command submission, register offload, idle-power coordination, cursor offload, IPS residency queries, FAMS/FAMS2 control, and LSDMA command helpers.

## Important APIs/Data Structures

- `struct dc_reg_helper_state` tracks register command gathering/offload state, including burst-write decisions, command data, and sequence count.
- `struct dc_dmub_srv` holds the underlying `struct dmub_srv`, DC context, DM pointer, register helper state, idle-exit state, IPS driver signals, idle flags, and cursor-offload enablement.
- Core command APIs include `dc_dmub_srv_wait_for_pending()`, `dc_dmub_srv_cmd_list_queue_execute()`, `dc_dmub_srv_wait_for_idle()`, `dc_dmub_srv_cmd_run()`, `dc_dmub_srv_cmd_run_list()`, `dc_wake_and_execute_dmub_cmd()`, `dc_wake_and_execute_dmub_cmd_list()`, and `dc_wake_and_execute_gpint()`.
- Firmware feature APIs include boot/restore status, stream-mask notification, outbox trace reads, trace control, DRR/FAMS/FAMS2 updates, query caps, visual confirm color, SubVP command setup, diagnostics, DPIA trace, and pre-OS DMUB info logging.
- Power/idle APIs include hardware power status, idle optimization apply, DC power-state set/notify, missing-detect polling, and hardware release.
- Cursor APIs include cursor update to DMU, cursor offload init/control/program, and offload enable query.
- LSDMA APIs include initialization plus linear, sub-window, tiled-to-tiled, PIO copy, PIO constfill, and poll-reg-write commands.
- `struct lsdma_linear_sub_window_copy_params`, `struct lsdma_send_tiled_to_tiled_copy_command_params`, and `struct ips_residency_info` describe public helper payloads.

## Control Flow

The header establishes two command-submission layers. Low-level `dc_dmub_srv_cmd_*` functions queue and wait on DMUB ring-buffer commands. Higher-level `dc_wake_and_execute_*` helpers wrap submission with idle-power wake/reallow behavior and are documented as the preferred command path when the DC lock is held.

Feature-specific APIs construct DMUB commands in the implementation: DRR/FAMS update timing parameters, SubVP/FAMS2 setup, cursor offload state, IPS residency measurement/query, LSDMA copy/fill/register commands, and boot-time CRC initialization. Idle-power APIs coordinate software state with DMCUB/PMFW shared-state signaling.

## Dependencies

- Includes `dm_services_types.h` and `dmub/dmub_srv.h`.
- Forward-declares DC objects such as `struct dc`, `struct pipe_ctx`, `struct dc_state`, `struct dc_surface_update`, and timing structures.
- Relies on DMUB command unions, GPINT command enums, wait-type enums, shared-state IPS types, LSDMA command payloads, and DC power-state enums from included DMUB/DC headers.

## Integration Points

This header is the contract between core DC code and DMUB firmware transport. `dc.h` and many core/link/power/color paths use these APIs to send firmware commands without directly manipulating the underlying `dmub_srv`. It also exposes helpers for display features that are firmware-assisted, including FAMS, SubVP, FAMS2, cursor offload, IPS residency, DPIA tracing, LSDMA, boot-time CRC, and low-power state management.

The wrapper is also a policy point: it knows when to wake hardware from idle, when to restore idle permission after command submission, and how to surface timeout diagnostics.

## Risks

- The command API depends on correct `union dmub_rb_cmd` header type, subtype, payload size, and multi-command chaining; mistakes can silently desynchronize firmware.
- Some helpers use no-wait submission, so callers must understand completion and ordering requirements.
- Idle-power wrappers assume the caller holds appropriate DC serialization; using lower-level command paths directly can bypass wake/reallow handling.
- LSDMA parameter structures use dense bitfields and split addresses; invalid ranges or zero sizes must be validated by callers/implementation.
- Cursor offload and shared-state IPS features require firmware feature bits and backing memory to be initialized before use.

## Test/Build Signals

Build coverage should compile all DMUB service users against this header and `dmub_srv.h`. Tests should cover command queueing with register and framebuffer inbox types, wait-with-reply behavior, idle wake/reallow sequencing, timeout diagnostics, GPINT response handling, FAMS/FAMS2 command construction, cursor offload gating, IPS residency query buffers, and every LSDMA helper payload mapping.
