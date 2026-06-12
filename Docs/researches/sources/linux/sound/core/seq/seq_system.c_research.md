# Research: sources/linux/sound/core/seq/seq_system.c

## Purpose
`seq_system.c` creates the ALSA sequencer internal System client, including the Timer port for queue control and the Announce port for client/port lifecycle notifications.

## Important APIs/Data Structures
Exported entry points are `snd_seq_system_broadcast()`, `snd_seq_system_notify()`, `snd_seq_system_client_init()`, and `snd_seq_system_client_done()`. Static state tracks `sysclient`, `announce_port`, and `announce_subscribed`.

## Control Flow
Initialization creates a kernel client named `System`, then creates a fixed Timer port whose input callback forwards events to `snd_seq_control_queue()`, and a fixed Announce port whose subscribe/unsubscribe callbacks maintain a subscription count. Broadcast helpers construct fixed-length events sourced from the Announce port and dispatch them to subscribers.

## Dependencies
The file depends on sequencer kernel-client APIs, queue control from `seq_queue.h`, and timer event definitions from `seq_timer.h`. It uses module ownership in port callbacks.

## Integration Points
Port and client lifecycle code calls notification macros from `seq_system.h`. Queue-control events sent to the System Timer port enter the queue/timer machinery through `event_input_timer()`.

## Risks
Broadcasting is suppressed when there are no announce subscribers or the announce port is unavailable. `announce_subscribed` is a simple counter modified in callbacks; correctness depends on sequencer subscription serialization. Initialization failure must delete any partially created system client.

## Test/Build Signals
Runtime signals include creation of system Timer and Announce ports, receipt of client/port start/change/exit events by subscribers, and queue start/stop/tempo control through the Timer port.
