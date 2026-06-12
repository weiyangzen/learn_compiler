# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn20.c

## Purpose
`dmub_dcn20.c` implements the DCN 2.0 DMUB hardware backend: register-table materialization, reset and reset release, firmware backdoor loading windows, inbox/outbox mailbox setup, GPINT access, boot option programming, time/status reads, and diagnostic capture.

## Important APIs/Data Structures
The exported register table is `dmub_srv_dcn20_regs`, built from `DMUB_COMMON_REGS`, `DMCUB_INTERNAL_REGS`, and `DMUB_COMMON_FIELDS`. Exported hardware functions include `dmub_dcn20_reset`, `dmub_dcn20_reset_release`, `dmub_dcn20_backdoor_load`, `dmub_dcn20_setup_windows`, mailbox pointer helpers, `dmub_dcn20_set_gpint`, `dmub_dcn20_is_gpint_acked`, `dmub_dcn20_get_fw_boot_status`, `dmub_dcn20_enable_dmub_boot_options`, `dmub_dcn20_skip_dmub_panel_power_sequence`, `dmub_dcn20_get_current_time`, and `dmub_dcn20_get_diagnostic_data`.

Private helpers `dmub_dcn20_get_fb_base_offset` and `dmub_dcn20_translate_addr` convert framebuffer addresses into the offset format expected by DMCUB region registers. `dmub_dcn20_use_cached_inbox` gates mailbox/window behavior by firmware version.

## Control Flow
Reset first checks whether DMCUB is already out of reset. If so, it sends `DMUB_GPINT__STOP_FW`, polls for ACK and `DMUB_GPINT__STOP_FW_RESPONSE`, clears the GPINT register, then asserts DMCUB and DMUIF reset and clears inbox/outbox pointers plus scratch0. Reset release deasserts DMUIF reset, writes a PSP version subset to scratch15, enables DMCUB and traceport, and releases soft reset.

Backdoor loading asserts secure reset, configures memory access space, translates code-window addresses, programs CW0 and CW1 region registers, then releases secure reset with memory unit ID `0x20`. Window setup programs CW2 through CW6, with special handling for empty CW2 and firmware-version-dependent placement of CW4 into either CW4 or legacy region4. Mailbox functions program base/size and read or write ring-buffer pointers.

## Dependencies
The file depends on `../dmub_srv.h`, `dmub_reg.h`, `dmub_dcn20.h`, DCN 2.0 offset and mask headers, `soc15_hw_ip.h`, and `vega10_ip_offset.h`. It depends heavily on register macros such as `REG_READ`, `REG_WRITE`, `REG_GET`, `REG_UPDATE`, `REG_UPDATE_2`, and `REG_SET_2`.

## Integration Points
The DMUB service assigns these functions into a hardware-function table for DCN20-class ASICs. The mailbox functions connect host ring-buffer memory with DMCUB registers, while GPINT functions are used by reset, stop, and synchronous firmware command paths. Diagnostic capture fills `dmub->debug` fields for timeout and failure reporting.

## Risks
Address translation assumes valid framebuffer base/offset information either in `dmub->soc_fb_info` or hardware VM registers. Firmware-version gating for cached inbox behavior is fragile because incorrect version interpretation changes mailbox base addresses and CW4 mapping. Reset loops have bounded polling and may force reset after timeout, so hung firmware can lose state. Diagnostic capture clears most of `dmub->debug`, preserving only timeout info.

## Test/Build Signals
Build signals include successful compilation against DCN 2.0 register headers and matching declarations in `dmub_dcn20.h`. Runtime signals include DMCUB enable state changing across reset/release, scratch0 boot status becoming valid, mailbox pointer registers moving, GPINT ACK matching commands, and diagnostic fields showing coherent scratch, fault, and CW enable values.
