# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c

## Purpose
Implements DCN 3.2 DMUB hardware operations and runtime register-table initialization. It handles firmware reset/release, backdoor code-window loading, framebuffer address translation, mailbox/outbox programming, GPINT, boot options, system-memory firmware mode, diagnostics, and SubVP surface-address scratch updates.

## Important APIs/Data Structures
Important exports include `dmub_srv_dcn32_regs_init`, `dmub_dcn32_reset`, `dmub_dcn32_backdoor_load`, `dmub_dcn32_setup_windows`, inbox/outbox pointer helpers, `dmub_dcn32_get_gpint_dataout`, `dmub_dcn32_get_diagnostic_data`, and `dmub_dcn32_save_surf_addr`. The implementation uses `struct dmub_srv_dcn32_regs`, `struct dmub_window`, `struct dmub_region`, `union dmub_addr`, `union dmub_gpint_data_register`, and `union dmub_fw_boot_status`.

## Control Flow
Register initialization fills offsets, masks, and shifts from `ctx->dcn_reg_offsets`. Reset sends `DMUB_GPINT__STOP_FW`, polls scratch7 and PWAIT status, asserts soft reset, disables DMUB, clears code windows and mailbox pointers, then clears GPINT. Firmware loading translates GPU addresses using framebuffer base/offset registers unless SOC info is already cached, programs CW0/CW1, and releases secure reset. Window setup programs CW3-CW6 plus region5. Command and status helpers directly read/write DMCUB mailbox, scratch, timer, and interrupt registers.

## Dependencies
Includes `dmub_srv.h`, `dmub_reg.h`, `dmub_dcn32.h`, `dc/dc_types.h`, `dc_hw_types.h`, and generated `dcn_3_2_0_offset.h` / `dcn_3_2_0_sh_mask.h`. It depends on DMUB register helper macros and ring/command definitions from the service layer.

## Integration Points
`dmub_srv.c` installs these functions for `DMUB_ASIC_DCN32` and `DMUB_ASIC_DCN321`. `dmub_srv_hw_init()` calls the reset, optional system-memory config, backdoor load, window setup, mailbox setup, boot option, and reset-release callbacks. Outbox1 helpers are used by `dmub_srv_stat_get_notification()`.

## Risks
Reset polling has a one-second timeout and triggers `BREAK_TO_DEBUGGER()` on timeout. Address translation assumes framebuffer base/offset semantics and can misprogram windows if SOC FB info or VM registers are wrong. SubVP scratch register use is index-sensitive and only handles indices 0 and 1. Several outbox helpers are intentionally lockless.

## Test/Build Signals
Build checks generated register symbols and callback signatures. Runtime signals include DMUB boot readiness, inbox1 command completion, outbox notifications, GPINT response/dataout clearing, diagnostic snapshots, and correct SubVP surface-address scratch toggling on DCN32 hardware.
