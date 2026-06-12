# Research: sources/linux/sound/pci/mixart/mixart_core.h

## Purpose
This header defines the miXart firmware mailbox protocol. It enumerates message IDs, request and response wire structures, packed stream/clock/level formats, timer notification payloads, and exported core mailbox/IRQ functions.

## Important APIs and Data Structures
`enum mixart_message_id` names connector, console, physical I/O, stream, system, service, and clock messages used throughout the driver. `struct mixart_msg` is the generic send/receive envelope: message ID, destination UID, payload pointer, and payload size.

Important protocol structs include connector enumeration and audio-info responses, streaming group create/delete requests and responses, stream and group state requests, timer notification samples, clock properties, stream format descriptors, physical I/O analog levels, input stream levels, and output stream levels. Most are `__packed` because the firmware consumes the exact binary layout.

Exported functions are the mailbox send variants, IRQ handlers, mailbox init/exit, and board reset.

## Control Flow
This header has no executable flow, but it defines the command sequences used in the C files. Pipe creation uses stream group messages, pipe start/stop uses group state messages plus system synchronization, stream trigger uses stage start/stop messages, format setup uses stream parameter messages, firmware enumeration uses connector and physical I/O messages, mixer controls use physical I/O and stream-level messages, and interrupts deliver timer notifications through `mixart_timer_notify`.

## Dependencies
The header depends on `struct mixart_uid` and miXart constants from `mixart.h`, and on kernel fixed-width integer types and `irqreturn_t`. It must be included after or alongside definitions that make those types visible.

## Integration Points
`mixart_core.c` uses the declarations to serialize and deserialize mailbox frames. `mixart.c` uses stream, group, clock, and timer-related definitions. `mixart_hwdep.c` uses enumeration, console, and firmware-setup message definitions. `mixart_mixer.c` uses physical I/O, connector, and stream-level messages.

## Risks
The packed structures encode a firmware ABI; field reordering, type widening, or alignment changes would break device communication. Some comments indicate arrays that are represented as single trailing elements in C because the driver only sends one instance. The timer notification stream count is capped by `MSG_DEFAULT_SIZE`; firmware messages larger than that would be rejected or truncated by the core receive path.

## Test and Build Signals
Build signals are clean compilation with no size or type mismatches in mailbox users. Runtime signals include valid status fields in command responses, successful clock and stream state transitions, correctly decoded timer positions, and mixer changes reflected by firmware without protocol errors.
