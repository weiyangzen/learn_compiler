# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c

## Purpose
Implements common DCN 3.5-family DMUB operations and runtime register initialization. It builds on DCN32 behavior with DCN35-specific clock gate controls, richer boot-option programming, hardware-powered checks, detection-needed status, and pre-OS firmware information extraction.

## Important APIs/Data Structures
Exports include `dmub_srv_dcn35_regs_init`, reset/load/window/mailbox helpers, `dmub_dcn35_enable_dmub_boot_options`, `dmub_dcn35_get_fw_boot_option`, `dmub_dcn35_get_preos_fw_info`, `dmub_dcn35_should_detect`, and `dmub_dcn35_is_hw_powered_up`. It uses `struct dmub_srv_dcn35_regs`, `struct dmub_srv_hw_params`, `union dmub_fw_boot_options`, `union dmub_fw_boot_status`, `struct dmub_window`, and `struct dmub_region`.

## Control Flow
Register initialization fills metadata from `ctx->dcn_reg_offsets`. Reset sends a stop GPINT, waits for acknowledgement, stop response, and PWAIT, then soft-resets/disables DMCUB and clears mailbox pointers. Reset release writes PSP version, disables LONO clock gates, enables DMCUB traceport, releases DMUIF reset, and releases soft reset. Boot options preserve selected pre-OS boot CRC fields while applying driver parameters. Pre-OS info reads scratch registers and CW5 window state only if scratch1 marks VBIOS firmware.

## Dependencies
Includes `dmub_srv.h`, `dc_types.h`, `dmub_reg.h`, `dmub_dcn35.h`, `dc/dc_types.h`, and generated `dcn_3_5_0_offset.h` / `dcn_3_5_0_sh_mask.h`. It relies on DMUB firmware unions and service debug/preos storage from the DMUB service.

## Integration Points
`dmub_srv.c` installs these callbacks for DCN35, DCN351, and DCN36, swapping only `init_reg_offsets` for the latter two variants. `dmub_srv_hw_init()` drives reset, window setup, boot options, mailbox setup, and reset release through these callbacks. Pre-OS info is exposed through `dmub_srv_get_preos_info()`.

## Risks
The `soc_fb_info` fast path is commented out in `dmub_dcn35_get_fb_base_offset`, so address translation always reads VM registers. Boot options mix new driver params with preserved firmware-provided CRC fields; accidental clearing can change boot behavior. Reset has bounded polls but forces reset after likely DMUB hangs. Lockless outbox access still depends on exclusive stat-path use.

## Test/Build Signals
Build validates generated DCN35 symbols and boot-option bitfield names. Runtime signals include DCN35-family DMUB boot, clock gate programming, mailbox readiness, GPINT acknowledgement, pre-OS trace buffer discovery, `should_detect` status, and powered-up checks.
