# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_enc.h

## Purpose
`s5p_mfc_enc.h` declares the public encoder-side entry points used by the Samsung MFC core to attach encoder codec callbacks, vb2 queue operations, V4L2 ioctl operations, controls, and default context initialization.

## Important APIs/Data Structures
- `get_enc_codec_ops()` returns the encoder `struct s5p_mfc_codec_ops`.
- `get_enc_queue_ops()` returns the encoder `struct vb2_ops`.
- `get_enc_v4l2_ioctl_ops()` returns the encoder `struct v4l2_ioctl_ops`.
- `s5p_mfc_enc_ctrls_setup()` allocates and registers encoder V4L2 controls for a context.
- `s5p_mfc_enc_ctrls_delete()` frees the encoder control handler.
- `s5p_mfc_enc_init()` installs default source and destination encoder formats into a context.

## Control Flow
This header has no runtime control flow. It forms the compile-time contract exported by `s5p_mfc_enc.c`; the core driver calls these functions while creating or destroying encoder contexts and queues.

## Dependencies
The declarations rely on forward-visible MFC, V4L2, and vb2 types supplied by the including translation unit, especially `struct s5p_mfc_ctx`, `struct s5p_mfc_codec_ops`, `struct vb2_ops`, and `struct v4l2_ioctl_ops`.

## Integration Points
The MFC top-level driver includes this header when wiring the encoder video device. The control setup/delete functions integrate with per-filehandle context lifetime, while the ops accessors integrate with V4L2 ioctl dispatch and videobuf2 queue construction.

## Risks
Because this header does not include the common MFC or V4L2 headers itself, include order matters in consumers. Any signature drift from `s5p_mfc_enc.c` would break encoder registration at build time.

## Test/Build Signals
A successful MFC driver build verifies that all declarations match their definitions. Functional signals come from opening the encoder node, seeing controls present, and confirming that vb2 and ioctl callbacks are installed through these accessors.
