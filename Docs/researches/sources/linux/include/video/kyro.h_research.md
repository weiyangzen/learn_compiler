# Research: sources/linux/include/video/kyro.h

## Purpose
`kyro.h` defines private state and userspace ioctl payloads for the Kyro framebuffer driver, especially video mode and overlay control.

## Important APIs/Data Structures
`struct kyrofb_info` stores MMIO base, a small palette, horizontal/vertical timing values, resolution, frequencies, pixel clock, depth, and write-combining cookie. `KYRO_IOC_MAGIC` and the six ioctl constants identify overlay creation, viewport setup, video mode selection, UV stride, overlay offset, and stride operations. `overlay_create`, `overlay_viewport_set`, and `set_video_mode` are userspace payload structures.

## Control Flow
Framebuffer mode setup populates timing fields in `kyrofb_info` and programs hardware registers through `regbase`. Userspace overlay control issues the ioctl commands with one of the defined payloads: create the overlay surface, set viewport, configure video mode, and then provide stride/offset information as needed.

## Dependencies
The header depends on Linux integer typedefs (`u32`, `s32`, `u8`) and ioctl macros (`_IO`) being available from the including context. It does not include those headers directly.

## Integration Points
The ioctl constants form the ABI between userspace overlay clients and the Kyro framebuffer driver. `kyrofb_info` integrates low-level register programming, fbdev palette state, mode timing, and write-combining setup.

## Risks
The ioctl payloads use plain typedef structs with fixed-width fields but no explicit padding/versioning, so ABI changes would be fragile. The viewport payload contains the misspelled field `xOrgin`, which callers must match exactly. Most ioctl definitions use `_IO` even when payloads are expected by convention, so validation must be handled carefully in the driver.

## Test/Build Signals
Build signals include the Kyro driver compiling with the ioctl constants and private state. Runtime signals include successful mode set, correct palette/depth behavior, and userspace overlay ioctls producing expected viewport, stride, and buffer-offset programming.
