# Research: sources/linux/sound/soc/fsl/imx-pcm-rpmsg.h

## Purpose
`imx-pcm-rpmsg.h` defines the i.MX RPMSG audio protocol and shared driver state used by the rpmsg bus glue, PCM component, and machine driver. It documents the SRTM packet layout and encodes command IDs, response codes, sample formats, channel codes, and in-kernel message containers.

## Important APIs/Data Structures
- Command constants cover TX/RX open/start/pause/restart/terminate/close/hw_param/buffer/suspend/resume, codec register access, and pointer commands.
- Type constants `MSG_TYPE_A`, `MSG_TYPE_B`, and `MSG_TYPE_C` distinguish requests, responses, and notifications.
- `struct rpmsg_head`, `struct param_s`, `struct param_r`, `struct rpmsg_s_msg`, `struct rpmsg_r_msg`, and `struct rpmsg_msg` model wire packets.
- `struct rpmsg_info` is the shared runtime state for endpoint, completions, messages, workqueue slots, callbacks, locks, QoS, and timers.

## Control Flow
The header has no executable control flow. Senders fill `rpmsg_msg.s_msg`, transmit it, and wait for matching `r_msg` responses. Notification messages update stream state and trigger callbacks. Workqueue and timer fields in `rpmsg_info` support deferred/coalesced message sending.

## Dependencies
- Includes PM QoS, interrupt, and DMAengine PCM headers.
- Constants `TX` and `RX` alias ALSA stream IDs, so array indexing assumes ALSA playback is zero and capture is one.
- Wire structures are `__packed`, matching remote firmware expectations.

## Integration Points
- Included by `imx-audio-rpmsg.c`, `imx-pcm-rpmsg.c`, and `imx-rpmsg.c`.
- Defines platform driver name `IMX_PCM_DRV_NAME` as `"imx_pcm_rpmsg"`.
- Provides the protocol bridge between Linux ALSA state and remote SRTM audio service.

## Risks
- Protocol fields for addresses, sizes, and rates are plain unsigned integers; address width and endian assumptions must match firmware.
- Any command-number changes require synchronized firmware updates.
- The long shared `rpmsg_info` structure couples bus callback, PCM workqueue, and PM behavior tightly.

## Test/Build Signals
- Build signal is successful compilation of the RPMSG audio drivers that include this header.
- Runtime protocol tests should validate every command response, period-done notification, codec register command, suspend/resume command, and format/channel conversion.
