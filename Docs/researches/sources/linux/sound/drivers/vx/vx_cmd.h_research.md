# Research: sources/linux/sound/drivers/vx/vx_cmd.h

## Purpose

`vx_cmd.h` defines the symbolic DSP command IDs, protocol bit masks, notification constants, pipe/stream field encoders, time-delay flags, and helper functions used by the Digigram VX common driver code.

## Important APIs and Data Structures

- The command enum runs from `CMD_VERSION` through `CMD_GET_STREAM_VU_METER` and ends at `CMD_LAST_INDEX`.
- `struct vx_cmd_info` describes opcode, command length, DSP status-size mode, and fixed status length for each DSP command.
- Protocol constants cover stream opcodes, delayed-command bits, notification IDs, pipe management masks, command masks, clock modification bits, time-code bits, signal management, and PCX time masks.
- `vx_init_rmh()` is declared for command initialization.
- Inline helpers `vx_set_pipe_cmd_params()` and `vx_set_stream_cmd_params()` encode capture/playback direction and pipe/stream indexes into `rmh->Cmd[0]`.

## Control Flow

Higher-level VX code chooses a `CMD_*` value, initializes an RMH through `vx_init_rmh()`, applies command-specific fields or one of the inline parameter helpers, then sends the message to the DSP. The header defines the bit layout used consistently across these call sites.

## Dependencies

This header depends on `<sound/vx_core.h>` being included by C files for `struct vx_rmh` and related constants. It uses fixed-width integer types and ALSA/kernel conventions through the including files.

## Integration Points

The header is included by VX core, PCM, mixer, and UER implementation files. It is the local protocol contract between symbolic ALSA driver operations and the Digigram DSP request format.

## Risks

Because bit masks encode hardware/DSP protocol fields, small changes can alter command meaning across the entire VX library. The inline helpers assume `rmh->Cmd[0]` was already initialized with the command opcode and only OR in fields. Field widths are limited by `MASK_FIRST_FIELD` and `FIELD_SIZE`; callers must validate indexes before encoding.

## Test and Build Signals

Build validation is broad because most VX files include this header. Runtime signals include correct pipe numbering for playback/capture, stream commands affecting the intended pipe, delayed commands carrying valid time fields, and DSP notification/event parsing matching the constants defined here.
