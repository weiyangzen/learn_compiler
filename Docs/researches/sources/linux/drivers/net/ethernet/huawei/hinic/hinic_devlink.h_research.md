# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_devlink.h

## Purpose
`hinic_devlink.h` defines the firmware image contract and public devlink helper declarations for the HiNIC driver.

## Important APIs/data structures
The file defines firmware update constants including `HINIC_MAGIC_NUM`, `UPDATEFW_IMAGE_HEAD_SIZE`, update types, max fragment length, and firmware mismatch error. `enum hinic_fw_type` enumerates firmware section types. Macros define required image section bitmasks for cold, hot, and config-only updates. Structures `fw_section_info_st`, `fw_image_st`, and `host_image_st` describe on-file and parsed firmware metadata. Public declarations cover devlink allocation/free/register/unregister and health reporter create/destroy.

## Control flow
No logic runs in the header. It defines the data layout consumed by `hinic_devlink.c` while validating images and fragmenting firmware updates.

## Dependencies
The header includes `<net/devlink.h>` and `hinic_dev.h`, giving access to devlink and `struct hinic_devlink_priv`. The firmware layouts must match the update image format expected by device firmware.

## Integration points
`hinic_devlink.c` implements the declared helpers. Main driver code uses the helper API to manage devlink lifetime, while devlink flash update uses the firmware layout and section masks defined here.

## Risks
Changing constants or enum values can make the driver incompatible with existing firmware images. The image header includes fixed arrays and reserved fields; size assumptions are coupled to `UPDATEFW_IMAGE_HEAD_SIZE`. Section bitmask macros use shifts by firmware type values, so new types must stay within safe bit ranges.

## Test/build signals
Successful build validates declarations and type visibility. Runtime signals include firmware images with matching magic and section layout passing validation, and devlink health reporters being created and destroyed without leaks.
