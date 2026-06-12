# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_srv.c

## Purpose
Implements the central DMUB service lifecycle and command interface. It selects ASIC-specific hardware callbacks, calculates firmware memory regions, initializes hardware windows and ring buffers, queues and executes framebuffer/register commands, polls for idle and power states, exposes GPINT/boot/diagnostic helpers, and synchronizes inbox/outbox state.

## Important APIs/Data Structures
Important APIs include `dmub_srv_create`, `dmub_srv_calc_region_info`, `dmub_srv_calc_mem_info`, `dmub_srv_hw_init`, `dmub_srv_hw_reset`, `dmub_srv_fb_cmd_queue`, `dmub_srv_fb_cmd_execute`, `dmub_srv_reg_cmd_execute`, `dmub_srv_wait_for_idle`, `dmub_srv_wait_for_pending`, `dmub_srv_update_inbox_status`, `dmub_srv_send_gpint_command`, `dmub_srv_get_outbox0_msg`, and firmware metadata helpers. Core data structures include `struct dmub_srv`, `struct dmub_srv_hw_funcs`, `struct dmub_srv_region_info`, `struct dmub_srv_fb_info`, `struct dmub_rb`, `struct dmub_window`, and firmware metadata structs/unions.

## Control Flow
`dmub_srv_create()` zeroes service state, stores client callbacks, selects an ASIC path in `dmub_srv_hw_setup()`, applies optional overrides, and validates required callbacks. `dmub_srv_hw_setup()` is a large switch mapping ASIC enums to register tables and function pointers. `dmub_srv_calc_region_info()` sizes windows, and `dmub_srv_hw_init()` builds windows, optionally backdoor-loads firmware, programs mailboxes/outboxes, initializes ring buffers, writes boot options, and releases reset. Command flow either pushes FB commands into inbox1 and updates WPTR or sends register inbox0 commands and tracks interrupt-driven pending state.

## Dependencies
Includes all generation headers from DCN20 through DCN42, `dmub_cmd.h`, `os_types.h`, and `dmub_srv.h`. It depends on ring-buffer helpers, firmware metadata layout, DMUB command unions, client-provided register IO, and generation-specific callbacks from the listed DCN files.

## Integration Points
This file is the integration hub for the listed DMUB generation files. Display manager code creates the service, provides memory and register IO callbacks, calls hardware init/reset, queues commands, polls completion, reads notifications through related stat paths, and gathers diagnostics/pre-OS info.

## Risks
Callback selection is dense and easy to regress when adding ASICs. Memory-region sizing and window top/base calculations must match firmware expectations. Register inbox pending accounting can wrap and relies on interrupt status semantics. The source contains suspicious duplicated text in the DCN20 reset assignment and `dmub_srv_update_reg_inbox0_status()` condition block, which merits review even if it currently compiles in this subset. Power-state checks reject commands in D3.

## Test/Build Signals
Build signals include unresolved generation symbols, struct layout drift, and syntax around the ASIC switch. Runtime signals include service creation status, DMUB boot, mailbox readiness, command queue/full/timeout statuses, ring pointer bounds checks, GPINT responses, outbox0 trace reads, pre-OS info, and diagnostics after timeouts.
