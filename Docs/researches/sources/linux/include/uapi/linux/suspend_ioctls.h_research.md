# Research: sources/linux/include/uapi/linux/suspend_ioctls.h

## Purpose
`suspend_ioctls.h` defines the /dev/snapshot suspend-to-disk ioctl ABI. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `resume_swap_area`; ioctl or command macros `_LINUX_SUSPEND_IOCTLS_H, SNAPSHOT_IOC_MAGIC, SNAPSHOT_FREEZE, SNAPSHOT_UNFREEZE, SNAPSHOT_ATOMIC_RESTORE, SNAPSHOT_FREE, SNAPSHOT_FREE_SWAP_PAGES, SNAPSHOT_S2RAM, SNAPSHOT_SET_SWAP_AREA, SNAPSHOT_GET_IMAGE_SIZE, and 7 more`; and notable constants/attributes `SNAPSHOT_IOC_MAGIC, SNAPSHOT_FREEZE, SNAPSHOT_UNFREEZE, SNAPSHOT_ATOMIC_RESTORE, SNAPSHOT_FREE, SNAPSHOT_FREE_SWAP_PAGES, SNAPSHOT_S2RAM, SNAPSHOT_SET_SWAP_AREA, SNAPSHOT_GET_IMAGE_SIZE, SNAPSHOT_PLATFORM_SUPPORT, SNAPSHOT_POWER_OFF, SNAPSHOT_CREATE_IMAGE, SNAPSHOT_PREF_IMAGE_SIZE, SNAPSHOT_AVAIL_SWAP_SIZE, and 2 more`.
The header exposes 17 preprocessor definitions, 1 named struct/union/enum references, and 0 enum entries or anonymous-enum constants detected from the file.

## Control flow
power-management tools freeze/unfreeze tasks, create or restore images, set resume swap areas, query image/swap sizes, allocate swap pages, and trigger power-off through SNAPSHOT_* ioctls. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/types.h>. These are the only dependencies visible in the listed source file.

## Integration points
uses linux/types.h for __kernel_loff_t and exposes the user/kernel contract for swsusp and hibernation tooling. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
ioctls affect global system state and swap storage; incorrect ordering can leave frozen tasks or unusable hibernation images. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/suspend_ioctls.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
