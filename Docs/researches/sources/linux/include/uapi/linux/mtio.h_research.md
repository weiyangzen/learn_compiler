# Research: sources/linux/include/uapi/linux/mtio.h

## Purpose
This header defines magnetic tape device ioctls, operation codes, status registers, density constants, and positioning structures for tape tools. The leading source comment describes: linux/mtio.h header file for Linux. Written by H. Bergman Modified for special ioctls provided by zftape in September 1997 by C.-J. Heine..

## Important APIs/Data Structures
Exported structs include `mtop`, `mtget`, `mtpos`. Ioctl-style macros include `MTIOCTOP` = `_IOW('m', 1, struct mtop)`, `MTIOCGET` = `_IOR('m', 2, struct mtget)`, `MTIOCPOS` = `_IOR('m', 3, struct mtpos)`. The header exports 95 object-like macros and 13 function-like helper macros; dominant macro families are `MT_ST` (38), `MT_ISARCHIVE` (4), `MT_ISFTAPE` (2), `MT_ISQIC02` (2), `MTBSF` (1), `MTBSFM` (1), `MTBSR` (1), `MTBSS` (1). Representative macros: `MTRESET` = `0`, `MTFSF` = `1`, `MTBSF` = `2`, `MTFSR` = `3`, `MTBSR` = `4`, `MTWEOF` = `5`, `MTREW` = `6`, `MTOFFL` = `7`, `MTNOP` = `8`, `MTRETEN` = `9`, plus 2 more.

## Control Flow
There is no local executable control flow. Runtime behavior occurs when user space fills these structures and passes the ioctl/netlink command numbers to the owning driver, which interprets the fixed layout and command ordinal.

## Dependencies
It includes `<linux/types.h>`, `<linux/ioctl.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include device-specific character/block drivers and low-level management tools that pass these structures through ioctl or netlink calls. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Ioctl numbers encode direction, type, ordinal, and structure size, so structure changes or reused ordinals can silently break existing binaries. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include ioctl-number compatibility checks, userspace management-tool builds, and driver selftests that copy these exact structures across the user/kernel boundary. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/mtio.h_research.md`; no checklist state is modified.
