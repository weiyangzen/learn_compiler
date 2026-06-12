# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c

## Purpose
`dmub_dcn31.c` implements the DCN 3.1 DMUB hardware backend. It defines a DCN31-specific register table and runtime functions for reset, firmware loading, region setup, mailbox access, GPINT dataout handling, boot options, diagnostics, and detection-needed checks.

## Important APIs/Data Structures
The exported register table is `dmub_srv_dcn31_regs`, using `struct dmub_srv_dcn31_regs` from `dmub_dcn31.h`. Exported functions include `dmub_dcn31_reset`, `dmub_dcn31_reset_release`, `dmub_dcn31_backdoor_load`, `dmub_dcn31_setup_windows`, mailbox and outbox helpers, `dmub_dcn31_is_hw_init`, `dmub_dcn31_is_supported`, `dmub_dcn31_is_psrsu_supported`, GPINT helpers, boot option helpers, `dmub_dcn31_get_diagnostic_data`, and `dmub_dcn31_should_detect`.

Private helpers `dmub_dcn31_get_fb_base_offset` and `dmub_dcn31_translate_addr` serve the same address-translation role as earlier generations for CW0/CW1.

## Control Flow
Reset checks `DMCUB_CNTL2.DMCUB_SOFT_RESET`; if firmware is running it sends a stop GPINT, polls for ACK, polls scratch7 for `DMUB_GPINT__STOP_FW_RESPONSE`, then waits for `DMCUB_PWAIT_MODE_STATUS`. If DMCUB is enabled it asserts soft reset through `DMCUB_CNTL2`, asserts DMUIF reset, disables DMCUB, clears inbox/outbox pointers and scratch0, then clears GPINT.

Backdoor load translates and programs CW0/CW1 while secure reset is asserted, then releases secure reset with memory unit ID `0x20`. Window setup ignores CW2 and `region6`, programs CW3-CW6 directly from supplied offsets, and mirrors CW5 into region5. Mailbox functions program base/size directly without the older cached-inbox fallback constants.

`dmub_dcn31_get_gpint_dataout` reads `DMCUB_GPINT_DATAOUT`, temporarily disables the GPINT interrupt, clears dataout, toggles the ACK bit, re-enables the interrupt, and returns the captured value. Diagnostic capture stores scratch, fault, inbox, outbox, enable, pwait, reset, traceport, and CW state into `dmub->debug`.

## Dependencies
The file includes `../dmub_srv.h`, `dmub_reg.h`, `dmub_dcn31.h`, `yellow_carp_offset.h`, and DCN 3.1.2 offset/mask headers. It uses `REG_OFFSET_EXP` because the DCN31 register names carry base-index metadata. It also uses `udelay`, register macros, and ABI unions from `dmub_cmd.h` through the included headers.

## Integration Points
DCN31-specific service dispatch binds this function set and register table for Yellow Carp/DCN31 hardware. GPINT dataout handling integrates with interrupt-driven firmware-to-host messages. Boot option programming passes platform capabilities such as DPIA support, USB4 CM version, power optimization, HBR3 SSC/VCO overrides, and bandwidth-allocation disablement to firmware through scratch14.

## Risks
Reset is more timing-sensitive than DCN20 because it waits up to 100000 microsecond-scale iterations for ACK, stop response, and pwait mode. `dmub_dcn31_is_hw_init` requires both DMCUB enable and the `dal_fw` scratch bit, so stale scratch state can affect detection. Boot option bits are densely packed ABI fields; incorrect platform parameters can enable or disable major firmware paths such as DPIA or power optimization.

## Test/Build Signals
Build success confirms DCN31-specific register structures match the selected headers. Runtime signals include clean reset/release, valid scratch0 DAL firmware status, mailbox pointer operation, GPINT dataout interrupts clearing correctly, `dmub_dcn31_should_detect` reflecting the detection-required scratch bit, and diagnostics showing coherent outbox and pwait fields.
