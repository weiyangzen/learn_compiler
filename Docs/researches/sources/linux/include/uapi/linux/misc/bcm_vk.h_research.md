# Research: sources/linux/include/uapi/linux/misc/bcm_vk.h

## Purpose
This header defines Broadcom VK misc-device user ABI ioctls and fixed-size message/header structures for card status, image loading, reset, and message queue interactions. The leading source comment describes: Type of image.

## Important APIs/Data Structures
Exported structs include `vk_image`, `vk_reset`. Ioctl-style macros include `VK_IOCTL_LOAD_IMAGE` = `_IOW(VK_MAGIC, 0x2, struct vk_image)`, `VK_IOCTL_RESET` = `_IOW(VK_MAGIC, 0x4, struct vk_reset)`. The header exports 39 object-like macros and 0 function-like helper macros; dominant macro families are `VK_FWSTS` (31), `VK_BAR` (2), `VK_IMAGE` (2), `VK_IOCTL` (2), `BCM_VK` (1), `VK_MAGIC` (1). Representative macros: `BCM_VK_MAX_FILENAME` = `64`, `VK_IMAGE_TYPE_BOOT1` = `1`, `VK_IMAGE_TYPE_BOOT2` = `2`, `VK_MAGIC` = `0x5e`, `VK_IOCTL_LOAD_IMAGE` = `_IOW(VK_MAGIC, 0x2, struct vk_image)`, `VK_IOCTL_RESET` = `_IOW(VK_MAGIC, 0x4, struct vk_reset)`, `VK_BAR_FWSTS` = `0x41c`, `VK_BAR_COP_FWSTS` = `0x428`, `VK_FWSTS_RELOCATION_ENTRY` = `(1UL << 0)`, `VK_FWSTS_RELOCATION_EXIT` = `(1UL << 1)`, plus 2 more.

## Control Flow
There is no local executable control flow. Runtime behavior occurs when user space fills these structures and passes the ioctl/netlink command numbers to the owning driver, which interprets the fixed layout and command ordinal.

## Dependencies
It includes `<linux/ioctl.h>`, `<linux/types.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include device-specific character/block drivers and low-level management tools that pass these structures through ioctl or netlink calls. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Ioctl numbers encode direction, type, ordinal, and structure size, so structure changes or reused ordinals can silently break existing binaries. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include ioctl-number compatibility checks, userspace management-tool builds, and driver selftests that copy these exact structures across the user/kernel boundary. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/misc/bcm_vk.h_research.md`; no checklist state is modified.
