# Research: sources/linux/include/uapi/linux/ndctl.h

## Purpose
This header defines ioctl payloads and constants for libnvdimm/NVDIMM bus, DIMM, region, namespace, security, and firmware-control operations. The leading source comment describes: This program is free software; you can redistribute it and/or modify it under the terms and conditions of the GNU Lesser General Public License, version 2.1, as published by the Free Software Foundation. This program is distributed in the h.

## Important APIs/Data Structures
Exported structs include `nd_cmd_dimm_flags`, `nd_cmd_get_config_size`, `nd_cmd_get_config_data_hdr`, `nd_cmd_set_config_hdr`, `nd_cmd_vendor_hdr`, `nd_cmd_vendor_tail`, `nd_cmd_ars_cap`, `nd_cmd_ars_start`, `nd_cmd_ars_status`, `nd_ars_record`, `nd_cmd_clear_error`, `nd_cmd_pkg`. Named enums include `nd_driver_flags`, `ars_masks`. Ioctl-style macros include `ND_IOCTL_DIMM_FLAGS` = `_IOWR(ND_IOCTL, ND_CMD_DIMM_FLAGS,\`, `ND_IOCTL_GET_CONFIG_SIZE` = `_IOWR(ND_IOCTL, ND_CMD_GET_CONFIG_SIZE,\`, `ND_IOCTL_GET_CONFIG_DATA` = `_IOWR(ND_IOCTL, ND_CMD_GET_CONFIG_DATA,\`, `ND_IOCTL_SET_CONFIG_DATA` = `_IOWR(ND_IOCTL, ND_CMD_SET_CONFIG_DATA,\`, `ND_IOCTL_VENDOR` = `_IOWR(ND_IOCTL, ND_CMD_VENDOR,\`, `ND_IOCTL_ARS_CAP` = `_IOWR(ND_IOCTL, ND_CMD_ARS_CAP,\`, `ND_IOCTL_ARS_START` = `_IOWR(ND_IOCTL, ND_CMD_ARS_START,\`, `ND_IOCTL_ARS_STATUS` = `_IOWR(ND_IOCTL, ND_CMD_ARS_STATUS,\`, `ND_IOCTL_CLEAR_ERROR` = `_IOWR(ND_IOCTL, ND_CMD_CLEAR_ERROR,\`, `ND_IOCTL_CALL` = `_IOWR(ND_IOCTL, ND_CMD_CALL,\`. The header exports 27 object-like macros and 0 function-like helper macros; dominant macro families are `ND_IOCTL` (11), `NVDIMM_FAMILY` (7), `ND_DEVICE` (6), `NVDIMM_BUS` (3). Representative macros: `ND_IOCTL` = `'N'`, `ND_IOCTL_DIMM_FLAGS` = `_IOWR(ND_IOCTL, ND_CMD_DIMM_FLAGS,\`, `ND_IOCTL_GET_CONFIG_SIZE` = `_IOWR(ND_IOCTL, ND_CMD_GET_CONFIG_SIZE,\`, `ND_IOCTL_GET_CONFIG_DATA` = `_IOWR(ND_IOCTL, ND_CMD_GET_CONFIG_DATA,\`, `ND_IOCTL_SET_CONFIG_DATA` = `_IOWR(ND_IOCTL, ND_CMD_SET_CONFIG_DATA,\`, `ND_IOCTL_VENDOR` = `_IOWR(ND_IOCTL, ND_CMD_VENDOR,\`, `ND_IOCTL_ARS_CAP` = `_IOWR(ND_IOCTL, ND_CMD_ARS_CAP,\`, `ND_IOCTL_ARS_START` = `_IOWR(ND_IOCTL, ND_CMD_ARS_START,\`, `ND_IOCTL_ARS_STATUS` = `_IOWR(ND_IOCTL, ND_CMD_ARS_STATUS,\`, `ND_IOCTL_CLEAR_ERROR` = `_IOWR(ND_IOCTL, ND_CMD_CLEAR_ERROR,\`, plus 2 more.

## Control Flow
There is no local executable control flow. Runtime behavior occurs when user space fills these structures and passes the ioctl/netlink command numbers to the owning driver, which interprets the fixed layout and command ordinal.

## Dependencies
It includes `<linux/types.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include device-specific character/block drivers and low-level management tools that pass these structures through ioctl or netlink calls. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Ioctl numbers encode direction, type, ordinal, and structure size, so structure changes or reused ordinals can silently break existing binaries. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include ioctl-number compatibility checks, userspace management-tool builds, and driver selftests that copy these exact structures across the user/kernel boundary. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/ndctl.h_research.md`; no checklist state is modified.
