# Research: sources/linux/include/uapi/linux/mqueue.h

## Purpose
This header defines POSIX message-queue ioctl constants and notification-cookie structure used by mqueue file descriptors. The leading source comment describes: This program is free software; you can redistribute it and/or modify it under the terms of the GNU Lesser General Public License as published by the Free Software Foundation; either version 2.1 of the License, or (at your option) any later .

## Important APIs/Data Structures
Exported structs include `mq_attr`. The header exports 6 object-like macros and 0 function-like helper macros; dominant macro families are `MQ_BYTES` (1), `MQ_PRIO` (1), `NOTIFY_COOKIE` (1), `NOTIFY_NONE` (1), `NOTIFY_REMOVED` (1), `NOTIFY_WOKENUP` (1). Representative macros: `MQ_PRIO_MAX` = `32768`, `MQ_BYTES_MAX` = `819200`, `NOTIFY_NONE` = `0`, `NOTIFY_WOKENUP` = `1`, `NOTIFY_REMOVED` = `2`, `NOTIFY_COOKIE_LEN` = `32`.

## Control Flow
There is no runtime control flow in this header. The effective flow is ABI selection at compile/preprocess time: include guards prevent duplicate definitions, macros expand to numeric flags or helper expressions, and user/kernel callers populate the exported structures before syscalls, ioctls, socket options, or netlink messages consume them.

## Dependencies
It includes `<linux/types.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include filesystem utilities, ioctl callers, boot-sector parsers, and kernel filesystem code that must agree on on-disk or ioctl layouts. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
On-disk structures and ioctl layouts must remain byte-stable; host endianness, packed timestamps, and legacy magic values are common parser hazards. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include filesystem utility builds, ioctl tests, and image/parser tests that verify structure sizes and legacy magic values. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/mqueue.h_research.md`; no checklist state is modified.
