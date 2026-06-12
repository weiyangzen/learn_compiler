# Research: sources/linux/include/sound/asequencer.h

## Purpose
This header provides kernel-side helper macros for ALSA sequencer events. It wraps the UAPI sequencer definitions with type, length, timestamp, priority, direct-dispatch, UMP, and queue-sync helper checks.

## Important APIs/Data Structures
The main APIs are macros such as `snd_seq_event_bounce_ext_data()`, event class checks for result/channel/note/control/queue/message/sample/user/fixed/variable/reserved events, `snd_seq_ev_is_direct()`, priority checks, length-type checks, timestamp-type checks, time-mode checks, `snd_seq_ev_is_ump()`, and `snd_seq_queue_sync_port()`. Event structures and constants come from `uapi/sound/asequencer.h`.

## Control Flow
There is no function flow. Sequencer code evaluates these macros while routing, filtering, copying, or scheduling events. The UMP helper depends on `CONFIG_SND_SEQ_UMP` and the event flag, making UMP handling conditional at compile/runtime.

## Dependencies
The header includes Linux ioctl definitions, `sound/asound.h`, and the UAPI sequencer header. It relies on the layout and numeric event ranges defined by the UAPI.

## Integration Points
It integrates kernel sequencer clients, routing code, queue management, and compatibility paths with the stable ALSA sequencer event ABI. The queue sync helper encodes the convention that sync ports are offset by 16 from queue IDs.

## Risks
The event classification macros assume numeric ranges remain aligned with UAPI definitions. Macros evaluate their `ev` argument multiple times in some cases, so callers should pass simple pointers. `snd_seq_event_bounce_ext_data()` performs pointer arithmetic on external data and assumes the bounce header layout is present.

## Test/Build Signals
Build signals include sequencer builds with and without `CONFIG_SND_SEQ_UMP`. Runtime signals include correct routing of note/control/queue events, direct queue behavior for `SNDRV_SEQ_QUEUE_DIRECT`, correct handling of variable-length event data, and UMP events recognized only when configured.

