# Research: sources/linux/drivers/media/pci/ivtv/ivtv-controls.c

## Purpose
`ivtv-controls.c` connects generic cx2341x and V4L2 control operations to ivtv-specific state changes, firmware mailbox commands, video decoder formatting, audio clock selection, and VBI MPEG insertion state. It is the small adapter layer between the V4L2 control framework and the driver's hardware/firmware side effects.

## Important APIs/Data Structures
- `ivtv_cxhdl_ops` is a `struct cx2341x_handler_ops` table used by `itv->cxhdl` for audio mode, sampling frequency, video encoding, and stream VBI format changes.
- `ivtv_hdl_out_ops` is a `struct v4l2_ctrl_ops` table for decoder-output controls, including volatile PTS/frame retrieval and audio playback mode changes.
- `ivtv_g_pts_frame(struct ivtv *itv, s64 *pts, s64 *frame)` exposes decoder timing as PTS and frame count, caching results in `itv->last_dec_timing`.
- `ivtv_s_stream_vbi_fmt()` manages `itv->vbi.insert_mpeg`, allocates `IVTV_VBI_FRAMES` VBI insertion buffers, and ensures a sliced service set exists when MPEG VBI insertion is enabled.
- `ivtv_s_ctrl()` writes decoder audio playback mode with `CX2341X_DEC_SET_AUDIO_MODE`.

## Control Flow
When cx2341x controls change, the cx2341x handler calls the relevant operation. VBI format changes allocate buffers on first enable, update `insert_mpeg`, and default the sliced VBI service set based on 50/60 Hz state. MPEG-1 video encoding changes adjust the active video subdev pad format width. Audio sampling frequency changes broadcast clock frequency updates to all audio subdevices. Decoder timing reads first serve cached values if valid, otherwise query firmware only while decoding is active.

## Dependencies
The file depends on `ivtv-driver.h`, `ivtv-ioctl.h`, `ivtv-controls.h`, and `ivtv-mailbox.h`. It relies on V4L2 controls, the cx2341x handler API, ivtv VBI helpers (`ivtv_get_service_set`, `ivtv_expand_service_set`), V4L2 subdevice calls, and firmware mailbox APIs (`ivtv_api`, `ivtv_vapi`).

## Integration Points
- `ivtv-driver.c` installs `ivtv_cxhdl_ops` during probe and creates output controls using `ivtv_hdl_out_ops`.
- `ivtv-fileops.c` and VBI processing depend on `itv->vbi.insert_mpeg` and allocated `sliced_mpeg_data`.
- Decoder poll/read paths depend on `IVTV_F_I_VALID_DEC_TIMINGS` and `last_dec_timing` state maintained here and by interrupt code.
- Audio routing and subdevice code receive clock frequency changes through `ivtv_call_all()`.

## Risks
The VBI allocation uses hardcoded 2049-byte buffers and frees only on allocation failure here; lifecycle cleanup is elsewhere, so mismatched allocation assumptions can leak or corrupt VBI insertion. `ivtv_s_video_encoding()` assumes `itv->sd_video` exists. Decoder timing cache validity must be cleared by other paths when timing changes, otherwise volatile controls can report stale data. Audio playback control values are stored as V4L2 menu value minus one, so menu layout changes require care.

## Test/Build Signals
Compile coverage verifies control op signatures and firmware command constants. Runtime signals include successful control handler initialization in probe, correct `VIDIOC_S_CTRL` behavior for MPEG/audio/VBI controls, VBI insertion output containing expected sliced data, and PTS/frame controls updating during decode without firmware errors.
