# Research: sources/linux/include/uapi/linux/dvb/osd.h

## Purpose
This header defines the deprecated DVB On Screen Display API used by old full-featured DVB hardware for palette, bitmap, window, pixel, and drawing commands.

## Important APIs/data structures
`OSD_Command` enumerates drawing and window commands such as open, close, show, hide, clear, fill, set palette, set transparency, set/get pixel, set row/block, fill row/block, line, query, test, text, set or move window, and open raw. `osd_cmd_t` carries a command, coordinates, color, and a userspace data pointer. `osd_raw_window_t` enumerates raw window pixel and video formats. `osd_cap_t` queries capabilities such as `OSD_CAP_MEMSIZE`.

The ioctl surface is `OSD_SEND_CMD` for command submission and `OSD_GET_CAPABILITY` for capability queries.

## Control flow
Userspace opens an OSD window with geometry and format encoded in command fields, configures palette or transparency, shows the OSD, then sends drawing commands or data pointers for rows, blocks, or text. It can query geometry or capabilities and close the OSD to release buffers.

## Dependencies
The header includes `linux/compiler.h` for `__user` pointer annotation and relies on ioctl macros from the including environment.

## Integration points
It integrates with legacy DVB video output hardware that can overlay graphics. It is conceptually paired with the deprecated DVB audio and video decoder APIs.

## Risks
The API is deprecated and should not be used for new drivers. `osd_cmd_t` contains a userspace pointer, so compatibility handling and bounds validation are critical. Many command arguments are multiplexed through generic coordinate and color fields, increasing the chance of caller/driver mismatch.

## Test/build signals
Build tests should verify the `__user` pointer field compiles in userspace. Runtime tests on compatible hardware can query memory size, open a small bitmap window, set palette entries, draw a pixel and block, show/hide, and close.
