# Research: sources/linux/sound/core/seq/seq_system.h

## Purpose
`seq_system.h` declares the internal System client notification interface and provides convenience macros for sequencer client and port lifecycle announcements.

## Important APIs/Data Structures
The header exposes `snd_seq_system_broadcast()`, `snd_seq_system_notify()`, `snd_seq_system_client_init()`, and `snd_seq_system_client_done()`. It defines `notify_event()` and typed wrappers such as `snd_seq_system_client_ev_client_start()` and `snd_seq_system_client_ev_port_change()`. `snd_seq_system_ump_notify()` reuses the broadcast path for UMP endpoint/function-block notifications.

## Control Flow
Callers use the macros to send fixed lifecycle events through the Announce port. UMP callers pass block ids through a layout compatible with `struct snd_seq_addr`, as documented in the inline helper.

## Dependencies
The header depends on `<sound/seq_kernel.h>` for event types, addresses, and dispatch-visible structures.

## Integration Points
Client manager and port management code call these macros during lifecycle transitions. UMP client code uses `snd_seq_system_ump_notify()` for endpoint and block change notifications.

## Risks
The UMP helper relies on structure compatibility with existing broadcast payload handling, so changes to event data layouts could break notification interpretation. Macro callers do not see dispatch errors from `notify_event()`.

## Test/Build Signals
Build coverage is basic sequencer support plus UMP notification compilation when UMP paths are enabled. Runtime signals include userspace receiving expected lifecycle and UMP notification events on the System Announce port.
