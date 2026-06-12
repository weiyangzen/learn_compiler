# Research: sources/linux/include/video/cvisionppc.h

## Purpose
This header defines CyberVision PPC framebuffer board constants and private state for PowerPC/Amiga graphics support.

## Important APIs/Data Structures
`cvppc_par` holds board-specific framebuffer state layered on PM2 framebuffer support. Constants define PCI bridge/config addresses, ROM, register region, framebuffer apertures, framebuffer size, memory configuration values, memory clock, and bridge interrupt/endian flags.

## Control Flow
The driver maps fixed board regions, configures bridge endian/interrupt behavior, applies memory configuration, and uses PM2 framebuffer routines for display operation.

## Dependencies
It includes `"pm2fb.h"` and depends on platform-specific address mapping for the CyberVision PPC hardware.

## Integration Points
It integrates with the PM2 framebuffer driver and Amiga/PowerPC board support code.

## Risks
Hard-coded physical addresses and memory config constants are board-specific. Incorrect endian or bridge interrupt setup can prevent register access or interrupt delivery.

## Test/Build Signals
Signals include PowerPC framebuffer build success, device detection, mapped framebuffer aperture, and visible output on CyberVision PPC hardware.
