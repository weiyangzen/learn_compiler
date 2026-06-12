# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c

## Purpose
Implements DCN 4.2 DMUB operations with runtime register metadata. It combines DCN35-style boot/power/pre-OS behavior with DCN401-style register inbox0/outbox0 messaging.

## Important APIs/Data Structures
Exports `dmub_srv_dcn42_regs_init`, reset/load/window/mailbox helpers, boot-option programming, `dmub_dcn42_is_supported`, power/detect checks, pre-OS info extraction, and register inbox/outbox helpers. It uses `struct dmub_srv_dcn42_regs`, `union dmub_fw_boot_options`, `union dmub_fw_boot_status`, `union dmub_rb_cmd`, and standard DMUB window/region objects.

## Control Flow
Register initialization fills the mutable DCN42 table from `ctx->dcn_reg_offsets`. Reset and reset release follow the DCN35-style sequence with stop GPINT polling, mailbox cleanup, LONO clock gate disable, DMCUB enable, DMUIF reset release, and soft-reset release. Boot options set DPIA, USB4, power, clock, IPS, PHY-access, and bandwidth flags. Register inbox flow writes payload dwords then ready; response flow reads the response and 15 message registers.

## Dependencies
Includes `dmub_srv.h`, `dmub_reg.h`, `dmub_dcn35.h`, `dmub_dcn401.h`, `dmub_dcn42.h`, and generated `dcn_4_2_0_offset.h` / `dcn_4_2_0_sh_mask.h`. It depends on both DCN35 and DCN401 conceptual surfaces.

## Integration Points
`dmub_srv.c` selects these callbacks for `DMUB_ASIC_DCN42`, installs register inbox/outbox helpers, keeps default inbox type as framebuffer for now, and calls `dmub_srv_dcn42_regs_init` before register use. Pre-OS info is surfaced through the generic service API.

## Risks
`dmub_dcn42_is_supported()` always returns true, assuming DMUB is mandatory on this DCN generation. Like DCN35, SOC FB override logic is commented out in framebuffer-base lookup. Register inbox payload ordering and interrupt status/ack behavior must match firmware. As a hybrid implementation, it carries compatibility assumptions from both DCN35 and DCN401.

## Test/Build Signals
Build validates DCN42 generated register fields and command size. Runtime signals include DCN42 boot, mailbox readiness, powered-up/detect status, pre-OS trace info, GPINT dataout clearing, and both framebuffer and register inbox command paths.
