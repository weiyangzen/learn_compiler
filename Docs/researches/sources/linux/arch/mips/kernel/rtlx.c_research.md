# Research: sources/linux/arch/mips/kernel/rtlx.c

## Purpose
This file implements the core RTLX shared-memory channel protocol and character-device file operations used for communication between Linux and a service processor/VPE on MIPS MT systems.

## Important APIs/data structures
- Global protocol state: `struct rtlx_info *rtlx`, `channel_wqs`, `rtlx_notify`, `aprp_hook`.
- Lifecycle and notification helpers: `rtlx_init`, `rtlx_starting`, `rtlx_stopping`, `rtlx_open`, `rtlx_release`.
- Channel readiness helpers: `rtlx_read_poll`, `rtlx_write_poll`, `write_spacefree`.
- Data movement helpers: `rtlx_read`, `rtlx_write`.
- Character-device glue: `file_open`, `file_release`, `file_poll`, `file_read`, `file_write`, and `rtlx_fops`.

## Control flow
When a user opens a channel, `rtlx_open()` ensures only one opener per channel, discovers the shared RTLX structure via `vpe_get_shared()`, optionally sleeps until the service processor publishes it, validates the shared header, and marks the Linux side of the channel as opened. Reads and writes operate on ring buffers inside `struct rtlx_channel`, using wait queues and mutexes for synchronization plus memory barriers around producer/consumer index updates. `rtlx_write()` notifies the service processor through `_interrupt_sp()` after committing data. Start/stop notifications clear cached pointers and wake sleepers so open/poll/read paths can re-evaluate availability.

## Dependencies
The file depends on VPE shared-memory publication, MIPS MT register helpers, kernel wait queues, copy_to/from_user helpers, and the MT-specific interrupt poke defined in `rtlx-mt.c`. It also relies on RTLX protocol layout from `<asm/rtlx.h>`.

## Integration points
This is the protocol core behind the `rtlx*` character devices created by `rtlx-mt.c`. It also exposes module init/exit through `module_init(rtlx_module_init)` and `module_exit(rtlx_module_exit)`, tying common protocol logic to the MT-specific device layer.

## Risks
The shared ring-buffer protocol depends on consistent index updates and cross-VPE memory ordering. Open-time synchronization against asynchronously loaded SP programs is also subtle. A stale or invalid shared pointer can break the whole channel set, and the file explicitly guards against that.

## Test/build signals
Build signals include successful linking against the MT-specific init/exit functions and VPE helpers. Runtime signals are successful open/read/write/poll behavior, correct blocking semantics, and stable recovery when the service processor starts or stops while user space holds channel devices open.
