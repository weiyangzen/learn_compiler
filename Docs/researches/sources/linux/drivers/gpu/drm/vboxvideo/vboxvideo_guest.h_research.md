# Research: sources/linux/drivers/gpu/drm/vboxvideo/vboxvideo_guest.h

## Purpose
Declares the guest-side VBVA buffer context and prototypes for HGSMI, modesetting, pointer, input mapping, mode hint, and VBVA ring-buffer helpers.

## Important APIs/Data Structures
- `struct vbva_buf_ctx` tracks buffer offset/length, overflow status, current record, and mapped `vbva_buffer` pointer.
- Function declarations cover HGSMI config/caps/cursor helpers, VBVA enable/disable/write/update helpers, and mode-info/input/mode-hint helpers.

## Control Flow
- Callers use the context to enable a screen's VBVA ring, begin an update, write one or more command payload chunks, and end the update.

## Dependencies
- Depends on Linux `gen_pool` and protocol structures from `vboxvideo.h`.

## Integration Points
- Shared by `hgsmi_base.c`, `modesetting.c`, `vbva_base.c`, `vbox_main.c`, and `vbox_mode.c`.

## Risks
- The context is mutable and host-shared; callers must serialize updates using the driver's hardware mutex where needed.

## Test/Build Signals
- Build signal is consistent prototypes across all vboxvideo translation units.
