# Research: sources/linux/drivers/misc/mei/hdcp/mei_hdcp.h

## Purpose
`mei_hdcp.h` is a small guard header for the MEI HDCP client driver. In this source subset, it provides only the include guard used by `mei_hdcp.c`.

## Important APIs/Data Structures
There are no local function declarations, constants, or structures in this file beyond `__MEI_HDCP_H__`. The HDCP command structures used by `mei_hdcp.c` come from included kernel/DRM MEI HDCP interface headers rather than this local header.

## Control Flow
The file has no executable control flow.

## Dependencies
The header has no includes of its own in this version. It is included by `mei_hdcp.c`, which relies on external DRM and MEI headers for the actual protocol definitions.

## Integration Points
Its only integration point is as the local header anchor for the HDCP driver. It can be expanded later if driver-private declarations need to be shared across multiple HDCP source files.

## Risks
The empty header can be misleading because `mei_hdcp.c` uses many `wired_cmd_*` and HDCP constants that are not defined here. Moving or splitting the implementation may require making this header substantive to avoid hidden dependencies on include order.

## Test/Build Signals
Compilation confirms the include guard is valid. There are no runtime signals specific to this file.
