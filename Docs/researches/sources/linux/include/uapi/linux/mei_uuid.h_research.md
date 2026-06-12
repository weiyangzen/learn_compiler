# Research: sources/linux/include/uapi/linux/mei_uuid.h

## Purpose
This header provides the little-endian UUID type used by Intel MEI UAPI structures. The leading source comment describes: MEI UUID definition Huang Ying <ying.huang@intel.com>.

## Important APIs/Data Structures
The header exports 1 object-like macros and 1 function-like helper macros; dominant macro families are `NULL_UUID` (1). Representative macros: `UUID_LE(a, b, c, d0, d1, d2, d3, d4, d5, d6, d7)` = `\`, `NULL_UUID_LE` = `\`. Function-like helpers include `UUID_LE(a, b, c, d0, d1, d2, d3, d4, d5, d6, d7)`.

## Control Flow
There is no local executable control flow. Runtime behavior occurs when user space fills these structures and passes the ioctl/netlink command numbers to the owning driver, which interprets the fixed layout and command ordinal.

## Dependencies
It includes `<linux/types.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include device-specific character/block drivers and low-level management tools that pass these structures through ioctl or netlink calls. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Ioctl numbers encode direction, type, ordinal, and structure size, so structure changes or reused ordinals can silently break existing binaries. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include ioctl-number compatibility checks, userspace management-tool builds, and driver selftests that copy these exact structures across the user/kernel boundary. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/mei_uuid.h_research.md`; no checklist state is modified.
