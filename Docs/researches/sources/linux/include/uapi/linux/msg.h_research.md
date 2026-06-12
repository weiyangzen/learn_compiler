# Research: sources/linux/include/uapi/linux/msg.h

## Purpose
This header defines System V message queue UAPI types, control commands, flags, and the msginfo/msgbuf structures used by msgctl/msgsnd/msgrcv. The leading source comment describes: ipcs ctl commands.

## Important APIs/Data Structures
Exported structs include `msqid_ds`, `msgbuf`, `msginfo`. The header exports 15 object-like macros and 0 function-like helper macros; dominant macro families are `MSG_STAT` (2), `MSGMAP` (1), `MSGMAX` (1), `MSGMNB` (1), `MSGMNI` (1), `MSGPOOL` (1), `MSGSEG` (1), `MSGSSZ` (1). Representative macros: `MSG_STAT` = `11`, `MSG_INFO` = `12`, `MSG_STAT_ANY` = `13`, `MSG_NOERROR` = `010000`, `MSG_EXCEPT` = `020000`, `MSG_COPY` = `040000`, `MSGMNI` = `32000`, `MSGMAX` = `8192`, `MSGMNB` = `16384`, `MSGPOOL` = `(MSGMNI * MSGMNB / 1024)`, plus 2 more.

## Control Flow
There is no runtime control flow in this header. The effective flow is ABI selection at compile/preprocess time: include guards prevent duplicate definitions, macros expand to numeric flags or helper expressions, and user/kernel callers populate the exported structures before syscalls, ioctls, socket options, or netlink messages consume them.

## Dependencies
It includes `<linux/ipc.h>`, `<asm/msgbuf.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include filesystem utilities, ioctl callers, boot-sector parsers, and kernel filesystem code that must agree on on-disk or ioctl layouts. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
On-disk structures and ioctl layouts must remain byte-stable; host endianness, packed timestamps, and legacy magic values are common parser hazards. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include filesystem utility builds, ioctl tests, and image/parser tests that verify structure sizes and legacy magic values. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/msg.h_research.md`; no checklist state is modified.
