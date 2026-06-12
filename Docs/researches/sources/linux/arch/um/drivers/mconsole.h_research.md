# Research: sources/linux/arch/um/drivers/mconsole.h

## Purpose
Wire-format and command-dispatch definitions for UML's management console protocol.

## Important APIs/data structures
Defines `struct mconsole_request`, `struct mconsole_reply`, `struct mconsole_notify`, `struct mconsole_command`, and `struct mc_request`, plus the `MCONSOLE_MAGIC`, version, and notification type constants.

## Control flow
User-side code fills or parses these packets; kernel-side code stores the parsed command, reply address, and saved registers in `struct mc_request` before dispatching handlers.

## Dependencies
Depends on `sysdep/ptrace.h` for saved register layout and is shared by both `mconsole_user.c` and `mconsole_kern.c`.

## Integration points
This header is the protocol boundary between the Unix-domain socket client side and the kernel-resident command handlers.

## Risks
Any format change is protocol-breaking. Versioning is explicit, but compatibility handling is narrow.

## Test/build signals
Signals are successful request parsing, meaningful replies, and correct notification packets sent to external listeners.
