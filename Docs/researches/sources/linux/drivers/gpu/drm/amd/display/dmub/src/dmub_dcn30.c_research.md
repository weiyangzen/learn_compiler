# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn30.c

## Purpose
`dmub_dcn30.c` provides the DCN 3.0/Sienna Cichlid DMUB register table and generation-specific firmware load/window setup behavior. It reuses most DCN20 hardware operations but overrides the code-window setup paths needed by this generation.

## Important APIs/Data Structures
The exported register table is `dmub_srv_dcn30_regs`, a `struct dmub_srv_common_regs`. Exported function overrides are `dmub_dcn30_backdoor_load` and `dmub_dcn30_setup_windows`.

Private helpers mirror DCN20: `dmub_dcn30_get_fb_base_offset` reads or uses cached framebuffer base/offset, and `dmub_dcn30_translate_addr` computes DMCUB-relative offsets. Window setup uses `struct dmub_window` inputs for CW2 through CW6.

## Control Flow
Backdoor load asserts secure reset, skips the DCN20 memory read/write-space programming because this generation lacks that `DMCUB_MEM_CNTL` behavior, translates CW0/CW1 through framebuffer base/offset, programs their region registers, and releases secure reset with memory unit ID `0x20`.

Window setup treats CW2 through CW7 as hardwired virtual addressing. It uses the input offsets directly rather than translating through framebuffer base/offset. Empty CW2 disables its registers. CW4 is still version-gated through `dmub_dcn20_use_cached_inbox`: newer firmware uses CW4 registers, while older firmware uses region4. CW5 is also mirrored into region5, and CW6 is programmed normally.

## Dependencies
The file includes `../dmub_srv.h`, `dmub_reg.h`, `dmub_dcn20.h`, `dmub_dcn30.h`, `sienna_cichlid_ip_offset.h`, and DCN 3.0.0 offset/mask headers. It depends on DCN20 helper `dmub_dcn20_use_cached_inbox` for firmware-version gating.

## Integration Points
The DMUB service can combine `dmub_srv_dcn30_regs` with these two DCN30 overrides and inherited DCN20 functions for reset, mailbox, GPINT, boot status, and diagnostics. The code-window setup is part of firmware loading and framebuffer-backed command/data region mapping.

## Risks
The split between translated CW0/CW1 and direct virtual addressing for CW2-CW7 is generation-specific; applying the wrong setup function can mis-map firmware memory. The legacy region4 path remains tied to firmware version, so incorrect version data can break inbox/outbox placement.

## Test/Build Signals
Build success confirms DCN 3.0 register names match the common macro list. Runtime signals include successful firmware load through CW0/CW1, mailbox operation using the selected CW4 or region4 path, and stable command exchange after reset/release on DCN30 hardware.
