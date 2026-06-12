# Research: sources/linux/drivers/video/fbdev/controlfb.h

## Purpose
This header defines the register layout and mode capability tables used by the PowerMac control framebuffer driver. It gives `controlfb.c` typed access to padded hardware registers, RADACAL colormap registers, precomputed timing fields, and supported Mac mode/color-depth combinations.

## Important APIs and Data Structures
`struct cmap_regs` models the RADACAL color map device with separated address, cursor palette, misc data, and LUT registers. `struct preg` and `struct control_regs` model the display adapter's padded register block. `struct control_regints` is a compact timing representation for vertical and horizontal fields. `struct control_regvals` groups raw register values, mode byte, RADACAL control byte, and three dot-clock parameters. `control_mac_modes` maps Mac video mode indices to maximum color modes for 2 MiB and 4 MiB VRAM.

## Control Flow
The header has no executable control flow, but its layouts drive the flow in `controlfb.c`: var-to-par fills `control_regvals`, hardware programming writes the corresponding `control_regs` fields, and initialization consults `control_mac_modes` when selecting a valid default mode.

## Dependencies
It depends on the Mac video mode numbering used by `macmodes.c` and on the exact PowerMac control hardware register spacing. `CTRLFB_OFF` is shared with framebuffer memory setup to reserve the hardware's pixel-zero offset.

## Integration Points
`controlfb.c` includes this file to interpret OF-mapped MMIO ranges and to validate NVRAM/boot/monitor-selected modes. The structures bridge fbdev's generic `fb_var_screeninfo` model to the adapter's low-level register fields.

## Risks
Any mismatch between these structures and the real hardware register padding causes wrong MMIO access. The static `control_mac_modes` table is compiled into each includer; it is intended for one driver but would be risky if included broadly. Unsupported modes use `-1` sentinels and require callers to validate indices carefully.

## Test and Build Signals
Build signals are compile-time layout use by `controlfb.c`. Runtime evidence includes successful mode validation against `control_mac_modes`, correct programming of horizontal/vertical timing registers, proper `CTRLFB_OFF` accounting in `fix.smem_start`, and stable colormap writes through `struct cmap_regs`.
