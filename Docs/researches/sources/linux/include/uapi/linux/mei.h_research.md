# Research: sources/linux/include/uapi/linux/mei.h

## Purpose
This header defines Intel Management Engine Interface user ABI ioctls for connecting a file descriptor to firmware clients, including notification and virtual-tagged connections. The leading source comment describes: Intel Management Engine Interface (Intel MEI) Linux driver Intel MEI Interface Header.

## Important APIs/Data Structures
Exported structs include `mei_client`, `mei_connect_client_data`, `mei_connect_client_vtag`, `mei_connect_client_data_vtag`. Ioctl-style macros include `IOCTL_MEI_NOTIFY_SET` = `_IOW('H', 0x02, __u32)`, `IOCTL_MEI_NOTIFY_GET` = `_IOR('H', 0x03, __u32)`. The header exports 4 object-like macros and 0 function-like helper macros; dominant macro families are `IOCTL_MEI` (4). Representative macros: `IOCTL_MEI_CONNECT_CLIENT` = `\`, `IOCTL_MEI_NOTIFY_SET` = `_IOW('H', 0x02, __u32)`, `IOCTL_MEI_NOTIFY_GET` = `_IOR('H', 0x03, __u32)`, `IOCTL_MEI_CONNECT_CLIENT_VTAG` = `\`.

## Control Flow
There is no local executable control flow. Runtime behavior occurs when user space fills these structures and passes the ioctl/netlink command numbers to the owning driver, which interprets the fixed layout and command ordinal.

## Dependencies
It includes `<linux/mei_uuid.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include device-specific character/block drivers and low-level management tools that pass these structures through ioctl or netlink calls. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Ioctl numbers encode direction, type, ordinal, and structure size, so structure changes or reused ordinals can silently break existing binaries. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include ioctl-number compatibility checks, userspace management-tool builds, and driver selftests that copy these exact structures across the user/kernel boundary. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/mei.h_research.md`; no checklist state is modified.
