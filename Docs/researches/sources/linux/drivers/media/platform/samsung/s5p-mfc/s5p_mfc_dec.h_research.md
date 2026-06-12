# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_dec.h

## Purpose
`s5p_mfc_dec.h` declares the decoder frontend hooks exported by `s5p_mfc_dec.c` to the core MFC driver.

## Important APIs/Data Structures
The declared APIs are `get_dec_codec_ops()`, `get_dec_queue_ops()`, `get_dec_v4l2_ioctl_ops()`, `s5p_mfc_dec_ctrls_setup()`, `s5p_mfc_dec_ctrls_delete()`, and `s5p_mfc_dec_init()`. They provide decoder-specific V4L2 ioctl handlers, videobuf2 queue operations, codec callbacks, control setup, control cleanup, and default format initialization.

## Control Flow
The header has no control flow. The core open path calls these functions when the opened video node is the decoder node.

## Dependencies
It depends on type declarations from `s5p_mfc_common.h` being visible before or through includes in C files, especially `struct s5p_mfc_ctx`, `struct s5p_mfc_codec_ops`, `struct vb2_ops`, and `struct v4l2_ioctl_ops`.

## Integration Points
`s5p_mfc.c` uses this header while creating decoder contexts and decoder video-device ioctl tables. Decoder queue operations are later invoked by videobuf2 and V4L2 core code.

## Risks
Prototype drift would break core/decoder linkage. The header does not itself include `s5p_mfc_common.h`, so include order matters in files that use these declarations.

## Test/Build Signals
Build signals are successful compilation of `s5p_mfc.c` and `s5p_mfc_dec.c` with matching prototypes. Runtime signals are decoder node open, control initialization, queue setup, and ioctl dispatch through returned ops.
