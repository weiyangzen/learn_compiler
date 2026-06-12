# Research: sources/linux/include/video/uvesafb.h

## Purpose
This header defines kernel-private VBE/VESA data structures and driver state for uvesafb, the userspace-assisted VESA framebuffer driver.

## Important APIs/Data Structures
`struct vbe_crtc_ib` is the packed VBE CRTC info block for custom timings. `struct vbe_mode_ib` is the packed VBE mode info block covering VBE 1.2, 2.0, and 3.0 fields, including direct-color layouts, linear framebuffer base, and max pixel clock. `struct uvesafb_pal_entry` stores packed DAC palette entries. `struct uvesafb_ktask` wraps a uapi `uvesafb_task` with kernel buffer/completion/ack state. `struct uvesafb_par` stores VBE info, mode list, CRTC state, PMI palette hooks, saved hardware state, refcount, selected mode, and MTRR handle. Macros define VBE mode attribute masks, default mode, timeout, task limit, exact-match flags, and DAC ports.

## Control Flow
The driver communicates with a userspace helper via `uvesafb_task` wrappers, receives VBE info and mode blocks, filters modes using `VBE_MODE_MASK` and exact resolution/depth flags, programs modes and optional CRTC timings, updates palettes through BIOS/PMI paths, and saves/restores VBE state during fb lifecycle operations.

## Dependencies
It includes `<uapi/video/uvesafb.h>` for the userspace task and VBE info definitions. It depends on kernel completion, atomic, and fixed-width type definitions supplied by includers.

## Integration Points
Integration points include the uvesafb userspace helper protocol, fbdev mode selection, VBE BIOS/PMI palette programming, MTRR setup for the linear framebuffer, and saved-state handling around driver unload or suspend.

## Risks
Packed VBE structures must match BIOS/userspace ABI byte-for-byte. The helper timeout and task limit can affect boot reliability. Bad mode filtering can select unsupported or non-linear modes. Incorrect state-save sizes or PMI addresses can leave the firmware display state unrecoverable.

## Test/Build Signals
Build signals include successful inclusion with the uapi header. Runtime signals include userspace helper replies within `UVESAFB_TIMEOUT`, correct mode enumeration, successful exact mode/depth selection, palette updates, and restore of original VBE state.
