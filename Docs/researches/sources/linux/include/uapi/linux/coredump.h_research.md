# Research: sources/linux/include/uapi/linux/coredump.h

## Purpose
This header defines the socket protocol by which the kernel and a userspace coredump server negotiate whether a coredump is handled by the kernel, userspace, rejected, or waited on.

## Important APIs/Data Structures
Feature flags are `COREDUMP_KERNEL`, `COREDUMP_USERSPACE`, `COREDUMP_REJECT`, and `COREDUMP_WAIT`. `struct coredump_req` is sent by the kernel with request size, known ack size, and supported feature mask. `struct coredump_ack` is sent by userspace with selected feature mask. `enum coredump_mark` reports negotiation success or failure with single-byte markers.

## Control Flow
On a coredump event, the kernel sends a request to the coredump server. Userspace reads or peeks the request size, sends an acknowledgement no larger than the kernel-supported ack size, and then the kernel returns a marker indicating whether size and mask validation succeeded.

## Dependencies
The header depends on Linux fixed-width types.

## Integration Points
It integrates kernel coredump handling, coredump server daemons, and socket-based crash collection policy.

## Risks
Userspace must honor size negotiation and only set mask bits offered by the kernel. Conflicting options and invalid sizes are explicitly rejected. Future struct growth requires consumers to discard unknown trailing request bytes safely.

## Test/Build Signals
Build signals are coredump server compilation. Runtime signals include valid request/ack exchange, correct rejection markers for too-small, too-large, unsupported, or conflicting acknowledgements, and expected kernel/userspace dump routing.
