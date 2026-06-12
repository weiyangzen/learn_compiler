# Research: sources/linux/drivers/media/usb/em28xx/em28xx.h

## Purpose

This header is the main internal contract for the em28xx driver family. It defines board IDs, shared constants, board description structures, input/audio/video/USB/I2C state, the central `struct em28xx`, extension callbacks, and cross-file helper declarations.

## Important APIs/Data Structures

- Board and hardware identity: `EM28XX_VERSION`, board ID macros, `enum em28xx_chip_id` from `em28xx-reg.h`, and `struct em28xx_board`.
- USB streaming: `struct em28xx_usb_bufs`, `struct em28xx_usb_ctl`, `enum em28xx_mode`, and URB helper declarations.
- Video/VBI state: `struct em28xx_fmt`, `struct em28xx_buffer`, `struct em28xx_dmaqueue`, and `struct em28xx_v4l2`.
- Board routing: `struct em28xx_input`, `enum enum28xx_itype`, audio mux/output enums, LED/button descriptors, decoder/sensor/adecoder enums, and the `INPUT(nr)` macro.
- I2C state: `enum em28xx_i2c_algo_type`, `struct em28xx_i2c_bus`, and adapter registration prototypes.
- Device lifetime and extension model: `struct em28xx`, `struct em28xx_ops`, `kref_to_dev()`, and extension registration/suspend/resume prototypes.

## Control Flow

There is no executable flow in this header, but it shapes the whole em28xx driver lifecycle. The core driver allocates and fills `struct em28xx`, registers I2C adapters, detects board metadata, and then invokes registered `struct em28xx_ops` extensions for V4L2, DVB, RC, and audio support.

Extensions store their private state through pointers inside `struct em28xx`, use `dev->lock` and `dev->slock` for shared state, call core helpers for register/URB/mode operations, and hold device lifetime references with `dev->ref`.

## Dependencies

- Linux kernel facilities include workqueues, I2C, mutexes, krefs, USB-facing state, and videobuf2.
- Media dependencies include V4L2 device/control/filehandle APIs, rc-core, tuner configuration headers, and videobuf2 vmalloc support.
- Includes `em28xx-reg.h`, making register and chip-ID constants available to all em28xx modules.

## Integration Points

- `em28xx-i2c.c` implements the I2C prototypes declared here.
- `em28xx-video.c`, `em28xx-vbi.c`, `em28xx-dvb.c`, and `em28xx-input.c` consume the shared device, board, USB, and extension structures.
- Core helpers declared here are implemented outside this work item and provide register access, AC97 access, URB allocation, mode switching, GPIO sequences, and extension dispatch.
- Board tables and USB ID tables are declared as external symbols and drive model-specific behavior across the extension files.

## Risks

- `struct em28xx` is a shared cross-module state object; field semantics and locking assumptions affect every extension.
- Bitfield flags encode device capabilities and disconnect state, so changing types or meanings can break conditional initialization.
- Resource bits for video and VBI are shared by the analog streaming path; stale definitions can allow invalid simultaneous users.
- Board metadata combines GPIO, tuner, decoder, audio, IR, LED, and button behavior; incorrect defaults ripple into multiple modules.
- The header exposes many core helper prototypes, so interface changes require synchronized edits across files not necessarily close together.

## Test/Build Signals

- Build failures reveal most signature or structure drift because many em28xx translation units include this header.
- Runtime signals include successful extension registration, I2C adapter setup, V4L2/DVB/RC initialization, and correct teardown through kref callbacks.
- Hardware coverage should exercise at least analog-only, DVB-only, hybrid, webcam, EM2800, EM25xx, and EM2874-family boards because the header carries variant-specific state for each.
