# Research: sources/linux/include/uapi/linux/mmc/ioctl.h

## Purpose
This header defines MMC block-device ioctl request structures, command flags, RPMB request handling, and multi-command submission layouts for user space issuing raw MMC commands. The leading source comment describes: Direction of data: nonzero = write, zero = read. Bit 31 selects 'Reliable Write' for RPMB..

## Important APIs/Data Structures
Exported structs include `mmc_ioc_cmd`, `mmc_ioc_multi_cmd`. Ioctl-style macros include `MMC_IOC_CMD` = `_IOWR(MMC_BLOCK_MAJOR, 0, struct mmc_ioc_cmd)`, `MMC_IOC_MULTI_CMD` = `_IOWR(MMC_BLOCK_MAJOR, 1, struct mmc_ioc_mult...`. The header exports 4 object-like macros and 1 function-like helper macros; dominant macro families are `MMC_IOC` (4). Representative macros: `mmc_ioc_cmd_set_data(ic, ptr)` = `ic.data_ptr = (__u64)(unsigned long) ptr`, `MMC_IOC_CMD` = `_IOWR(MMC_BLOCK_MAJOR, 0, struct mmc_ioc_cmd)`, `MMC_IOC_MULTI_CMD` = `_IOWR(MMC_BLOCK_MAJOR, 1, struct mmc_ioc_mult...`, `MMC_IOC_MAX_BYTES` = `(512L * 1024)`, `MMC_IOC_MAX_CMDS` = `255`.

## Control Flow
There is no local executable control flow. Runtime behavior occurs when user space fills these structures and passes the ioctl/netlink command numbers to the owning driver, which interprets the fixed layout and command ordinal.

## Dependencies
It includes `<linux/types.h>`, `<linux/major.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include device-specific character/block drivers and low-level management tools that pass these structures through ioctl or netlink calls. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Ioctl numbers encode direction, type, ordinal, and structure size, so structure changes or reused ordinals can silently break existing binaries. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include ioctl-number compatibility checks, userspace management-tool builds, and driver selftests that copy these exact structures across the user/kernel boundary. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/mmc/ioctl.h_research.md`; no checklist state is modified.
