# Research: sources/linux/drivers/media/usb/cx231xx/cx231xx.h

## Purpose

`cx231xx.h` is the main internal contract for the cx231xx driver family. It defines board IDs, device state, USB transfer state, V4L2/video/audio/DVB data structures, I2C/GPIO abstractions, mode enums, helper macros, and cross-file function prototypes used by analog, VBI, DVB, audio, core, cards, and input support.

## Important APIs/Data Structures

- Board and device identity: `CX231XX_BOARD_*`, `CX231XX_MAXBOARDS`, `struct cx231xx_board`, and external `cx231xx_boards[]`/`cx231xx_id_table[]`.
- Transfer state: `struct cx231xx_isoc_ctl`, `struct cx231xx_bulk_ctl`, `struct cx231xx_video_mode`, `struct cx231xx_dmaqueue`, and `enum TRANSFER_TYPE`.
- Buffering: `struct cx231xx_buffer` wraps `struct vb2_v4l2_buffer` and list nodes.
- Inputs and routing: `enum cx231xx_itype`, `enum cx231xx_v_input`, `enum cx231xx_amux`, `struct cx231xx_input`, and `INPUT(nr)`.
- Device state: `struct cx231xx` aggregates USB, V4L2, I2C, media-controller, queue, audio, DVB, board, GPIO, power, AFE, tuner, and streaming fields.
- I2C/control request helpers: `struct cx231xx_i2c`, `struct cx231xx_i2c_xfer_data`, and `struct VENDOR_REQUEST_IN`.
- Cross-module operation registration: `struct cx231xx_ops` for extensions.
- Helper macros: `cx25840_call`, `tuner_call`, and `call_all`.
- Inline helpers: `norm_maxw()` and `norm_maxh()`.

## Control Flow

This header has no executable control flow beyond small inline dimension helpers. It defines the shared objects that drive runtime flow: probe/configuration fills `struct cx231xx`; analog registration consumes board/input fields; vb2 streaming mutates `video_mode` and `vbi_mode`; USB callbacks update `cx231xx_dmaqueue`; I2C and control helpers access chip blocks; and extension callbacks initialize or close optional modules.

## Dependencies

- Includes Linux video, type, ioctl, I2C, workqueue, mutex, and USB headers.
- Includes media headers for cx2341x MPEG controls, vb2 vmalloc, V4L2 device/controls/file handles, rc-core, and I2C IR.
- Includes local register/config headers: `cx231xx-reg.h`, `cx231xx-pcb-cfg.h`, and `cx231xx-conf-reg.h`.
- Function prototypes depend on core, I2C, AV core, video, cards, DVB, 417 encoder, and IR implementation files outside this subset.

## Integration Points

- `cx231xx-video.c` uses this header for device state, board metadata, queue state, V4L2 registration, stream parser declarations, and helper prototypes.
- `cx231xx-vbi.c` uses the same queue and video-mode structures for VBI bulk capture.
- `cx231xx-reg.h` is included here, making register constants part of the common cx231xx namespace.
- DVB/audio/IR extension modules attach through pointers and `cx231xx_ops`.
- The V4L2 subdevice ecosystem integrates through `v4l2_device`, `v4l2_subdev` pointers, control handlers, media pads/entities, tuner callbacks, and board routing tables.

## Risks

- `struct cx231xx` is broad and shared across many modules; field changes can create large compile and runtime blast radius.
- Several state fields are bitfields or small integer flags with implicit meanings, such as `USE_ISO`, `mode_tv`, `vbi_or_sliced_cc_mode`, and board capability bits.
- Locking is distributed across `lock`, `ctrl_urb_lock`, `gpio_i2c_lock`, `i2c_lock`, per-mode spinlocks, and audio spinlocks; consumers must choose the correct lock for each field.
- The `INPUT(nr)` macro assumes a local variable named `dev`, which is convenient but fragile.
- Function prototypes expose many low-level hardware operations, so modules can bypass higher-level invariants if used carelessly.
- Queue and transfer structs are reused for raw video, VBI, sliced CC, and transport streams; new code must initialize all relevant state before streaming.

## Test/Build Signals

- Whole-driver compilation is the main signal for prototype and struct compatibility.
- Runtime signals include successful probe, board detection, I2C bus registration, V4L2 device registration, streaming across video/VBI/DVB paths, and clean disconnect.
- Locking and lifetime issues are best exposed by repeated open/close, suspend/resume, hot-unplug, and concurrent video/VBI/radio operation tests.
