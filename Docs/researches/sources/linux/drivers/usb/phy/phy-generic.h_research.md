# Research: sources/linux/drivers/usb/phy/phy-generic.h

## Purpose
This header defines the private state and helper prototypes for the generic NOP USB PHY implementation and its platform-specific wrappers.

## Important APIs/Data Structures
`struct usb_phy_generic` embeds `struct usb_phy` and stores the backing device, clock, optional `vcc` regulator, reset and VBUS GPIO descriptors, optional VBUS draw regulator, current VBUS draw enable state, current mA value, and cached VBUS state. It declares `usb_gen_phy_init()`, `usb_gen_phy_shutdown()`, and `usb_phy_gen_create_phy()`.

## Control Flow
The header contains no executable control flow. It defines state consumed by `phy-generic.c` and by wrapper drivers that embed `usb_phy_generic`.

## Dependencies
It includes legacy USB generic PHY definitions, GPIO consumer APIs, and regulator consumer APIs.

## Integration Points
AM335x and Keystone PHY drivers embed this structure and reuse the generic PHY creation path, then override selected callbacks. The generic platform driver uses the same structure for standalone NOP transceivers.

## Risks
Because wrapper drivers embed this struct, field layout and callback expectations are part of an internal ABI inside this directory. Consumers must call `usb_phy_gen_create_phy()` before using the embedded `usb_phy`.

## Test/Build Signals
Build validation is direct compilation of generic, AM335x, and Keystone PHY drivers. Runtime validation is successful initialization and shutdown through callbacks declared here.
