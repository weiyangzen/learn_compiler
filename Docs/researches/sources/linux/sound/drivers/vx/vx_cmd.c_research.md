# Research: sources/linux/sound/drivers/vx/vx_cmd.c

## Purpose

`vx_cmd.c` maps Digigram VX DSP command IDs to command opcodes, command lengths, status-size modes, and fixed status lengths. It provides the common initializer that turns a symbolic command enum into a ready `struct vx_rmh` request header.

## Important APIs and Data Structures

- `static const struct vx_cmd_info vx_dsp_cmds[]` is indexed by `enum` command IDs from `vx_cmd.h`.
- Each `vx_cmd_info` entry stores `opcode`, command word length, DSP status size type, and fixed status length.
- `vx_init_rmh(struct vx_rmh *rmh, unsigned int cmd)` initializes `LgCmd`, `LgStat`, `DspStat`, and `Cmd[0]` in an RMH.

## Control Flow

Callers create a local or embedded `struct vx_rmh`, call `vx_init_rmh()` with a command ID, then append or modify command words and dispatch the message with `vx_send_msg()` or `vx_send_msg_nolock()`. `vx_init_rmh()` checks that the command ID is below `CMD_LAST_INDEX`; otherwise it returns without initialization.

## Dependencies

The file depends on ALSA core/PCM headers, `<sound/vx_core.h>` for `struct vx_rmh` and RMH status constants, and `vx_cmd.h` for command IDs and bit masks.

## Integration Points

The command table is shared by VX core, PCM, mixer, and UER code. It centralizes DSP protocol constants so higher-level files can build commands by symbolic ID instead of repeating opcodes and response-size rules.

## Risks

The table must stay in exact index alignment with the enum in `vx_cmd.h`. A wrong opcode, length, or status size causes protocol-level corruption that can surface as timeouts, negative VX error codes, or misread status words. `vx_init_rmh()` does not clear the whole RMH, so callers must not depend on untouched fields unless they initialize them separately.

## Test and Build Signals

Build signals include successful compilation of all VX objects using `vx_init_rmh()`. Runtime signals include successful DSP command transactions for version/support queries, pipe allocation, PCM start/stop, clock changes, mixer level changes, and interrupt-event reads without DSP timeout or invalid-status errors.
