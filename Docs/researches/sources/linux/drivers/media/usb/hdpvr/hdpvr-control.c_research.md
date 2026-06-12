# Research: sources/linux/drivers/media/usb/hdpvr/hdpvr-control.c

## Purpose
Provides HD PVR hardware-control helpers used by probe, V4L2 controls, and stream setup. It packages USB control requests for video standard/input, audio input/codec, bitrate, GOP mode, picture settings, and signal queries.

## Important APIs/Data Structures
- `hdpvr_config_call()` sends a one-byte configuration value to the default vendor request/index.
- `get_video_info()` fills `struct hdpvr_video_info` from a 5-byte query containing width, height, and frame rate.
- `get_input_lines_info()` returns detected input line information.
- `hdpvr_set_bitrate()`, `hdpvr_set_audio()`, and `hdpvr_set_options()` apply fields from `struct hdpvr_options`.

## Control Flow
Callers update `dev->options`, then invoke these helpers to serialize USB control transfers through `dev->usbc_mutex` and `dev->usbc_buf`. `hdpvr_set_audio()` chooses the newer two-byte audio/codec request when `HDPVR_FLAG_AC3_CAP` is set; otherwise it falls back to a simple input selector. `hdpvr_set_options()` performs a sequence of best-effort configuration calls and returns success regardless of individual helper failures.

## Dependencies
Uses Linux USB control messaging, V4L2 logging, `hdpvr.h` constants, `dev->usbc_buf`, and `dev->usbc_mutex`.

## Integration Points
`hdpvr-core.c` calls `hdpvr_set_options()` during device initialization. `hdpvr-video.c` calls these helpers from V4L2 input/audio/control ioctls and stream-start validation.

## Risks
`hdpvr_set_options()` ignores return values, so partial configuration failures can be hidden. `get_input_lines_info()` suppresses the USB return value outside debug builds and returns data from the shared buffer. All helpers assume `dev->udev` and `dev->usbc_buf` are valid.

## Test/Build Signals
Build requires the prototypes in `hdpvr.h` to match. Runtime validation includes successful device initialization, working bitrate and picture controls, correct AAC/AC3 selection on capable firmware, and valid width/height/fps returned before streaming.
