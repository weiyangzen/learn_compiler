# Research: sources/linux/drivers/video/fbdev/nvidia/nv_of.c

## Purpose
`nv_of.c` provides Open Firmware EDID probing for NVIDIA fbdev. It is a fallback or companion to I2C DDC on systems whose firmware exposes display EDID properties in the device tree.

## Important APIs/Data Structures
The single exported API is `nvidia_probe_of_connector(struct fb_info *info, int conn, u8 **out_edid)`. It uses `struct device_node`, `pci_device_to_OF_node()`, `for_each_child_of_node()`, `of_get_property()`, and a property-name list containing firmware EDID variants such as `DFP,EDID`, `LCD,EDID`, `EDID`, `EDID1`, `EDID,B`, and `EDID,A`.

## Control Flow
The function finds the PCI device's OF node. On dual-head hardware, it scans child nodes whose `name` ends in `A` or `B` matching connector 1 or 2 and searches known EDID property names. If no child EDID is found, it searches the parent node. A found EDID is copied with `kmemdup()` into caller-owned memory and returned through `out_edid`; failure returns `-1`.

## Dependencies
The file depends on OF/device-tree APIs, PCI-to-OF mapping, fbdev data, NVIDIA private state, and `GFP_KERNEL` allocation. It includes `../edid.h` for EDID length expectations.

## Integration Points
`NVCommonSetup()` calls this function when I2C probing fails or as part of connector detection. The returned EDID is parsed by the fbdev EDID helpers in setup code and later freed by the caller.

## Risks
The dual-head child-node matching assumes a nonempty `name` property and uses the last character to infer head A/B. Firmware EDID property naming varies by platform, so the fixed property list can miss valid data. The function returns `-1` for both not-found and allocation failure, so callers cannot distinguish those causes.

## Test/Build Signals
Build requires OF APIs in the target configuration used by `CONFIG_FB_NVIDIA`. Runtime signals include the debug log `nvidiafb: Found OF EDID for head`. Tests should cover parent EDID, child A/B EDID, missing OF node, missing properties, and allocation failure handling.
