# Research: sources/linux/include/uapi/linux/nubus.h

## Purpose
This header exports NuBus category, device type, driver software, driver hardware, and ROM resource identifiers for userspace and driver-facing compatibility. It captures historical Macintosh NuBus enumeration constants.

## Important APIs/Data Structures
The file is enum-heavy. `enum nubus_category` identifies board, display, network, communications, font, CPU, and DuoDock categories. Type enums cover network, display, and CPU variants. `enum nubus_drsw` and `enum nubus_drhw` identify known software and hardware interfaces for Apple and third-party display/network hardware. Resource ID enums define common ROM directory entries, board resources, vendor fields, network MAC address, CPU memory/ROM info, and display mode resources.

## Control Flow
There are no callable APIs or runtime structs in this header. Consumers compare category/type/software/hardware tuples and resource IDs read from NuBus ROM directories, then select driver behavior or decode metadata based on the constants.

## Dependencies
The header includes `<linux/types.h>`, though the visible content is primarily enums. It has no ioctl, netlink, or syscall surface.

## Integration Points
Integration is with NuBus probing and ROM parsing code, especially legacy m68k Macintosh support and userspace diagnostics that decode slot resources. The comments document known tuples from historical tools and hardware.

## Risks
Several comments warn that hardware IDs may be unreliable or reused incorrectly by devices. Constants overlap across categories, so callers must interpret DrSW/DrHW values in the context of category and type. Because the header codifies legacy hardware knowledge, additions need care to avoid breaking existing matching assumptions.

## Test/Build Signals
Build signals are simple include compatibility. Functional validation would parse known NuBus ROM resources and verify category/type/resource IDs decode to expected device classes and resources.
