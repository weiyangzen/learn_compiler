# Research: sources/linux/include/uapi/linux/nbd.h

## Purpose
This header defines legacy Network Block Device ioctl numbers, request/reply wire structures, flags, and magic values. The leading source comment describes: 1999 Copyright (C) Pavel Machek, pavel@ucw.cz. This code is GPL. 1999/11/04 Copyright (C) 1999 VMware, Inc. (Regis "HPReg" Duchesne) Made nbd_end_request() use the io_request_lock 2001 Copyright (C) Steven Whitehouse New nbd_end_request() f.

## Important APIs/Data Structures
Exported structs include `nbd_request`, `nbd_reply`. Anonymous enum constants include `NBD_CMD_READ`, `NBD_CMD_WRITE`, `NBD_CMD_DISC`, `NBD_CMD_FLUSH`, `NBD_CMD_TRIM`, `NBD_CMD_WRITE_ZEROES`. Ioctl-style macros include `NBD_SET_SOCK` = `_IO( 0xab, 0 )`, `NBD_SET_BLKSIZE` = `_IO( 0xab, 1 )`, `NBD_SET_SIZE` = `_IO( 0xab, 2 )`, `NBD_DO_IT` = `_IO( 0xab, 3 )`, `NBD_CLEAR_SOCK` = `_IO( 0xab, 4 )`, `NBD_CLEAR_QUE` = `_IO( 0xab, 5 )`, `NBD_PRINT_DEBUG` = `_IO( 0xab, 6 )`, `NBD_SET_SIZE_BLOCKS` = `_IO( 0xab, 7 )`, `NBD_DISCONNECT` = `_IO( 0xab, 8 )`, `NBD_SET_TIMEOUT` = `_IO( 0xab, 9 )`, plus 1 more. The header exports 25 object-like macros and 0 function-like helper macros; dominant macro families are `NBD_FLAG` (8), `NBD_SET` (6), `NBD_CFLAG` (2), `NBD_CLEAR` (2), `NBD_CMD` (2), `NBD_DISCONNECT` (1), `NBD_DO` (1), `NBD_PRINT` (1). Representative macros: `NBD_SET_SOCK` = `_IO( 0xab, 0 )`, `NBD_SET_BLKSIZE` = `_IO( 0xab, 1 )`, `NBD_SET_SIZE` = `_IO( 0xab, 2 )`, `NBD_DO_IT` = `_IO( 0xab, 3 )`, `NBD_CLEAR_SOCK` = `_IO( 0xab, 4 )`, `NBD_CLEAR_QUE` = `_IO( 0xab, 5 )`, `NBD_PRINT_DEBUG` = `_IO( 0xab, 6 )`, `NBD_SET_SIZE_BLOCKS` = `_IO( 0xab, 7 )`, `NBD_DISCONNECT` = `_IO( 0xab, 8 )`, `NBD_SET_TIMEOUT` = `_IO( 0xab, 9 )`, plus 2 more.

## Control Flow
There is no local executable control flow. Runtime behavior occurs when user space fills these structures and passes the ioctl/netlink command numbers to the owning driver, which interprets the fixed layout and command ordinal.

## Dependencies
It includes `<linux/types.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include device-specific character/block drivers and low-level management tools that pass these structures through ioctl or netlink calls. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Ioctl numbers encode direction, type, ordinal, and structure size, so structure changes or reused ordinals can silently break existing binaries. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include ioctl-number compatibility checks, userspace management-tool builds, and driver selftests that copy these exact structures across the user/kernel boundary. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/nbd.h_research.md`; no checklist state is modified.
